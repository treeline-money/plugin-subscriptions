<script lang="ts">
  import { onMount, onDestroy } from "svelte";
  import type { PluginSDK } from "@treeline-money/plugin-sdk";
  import CurrencyTabs from "./CurrencyTabs.svelte";
  import { loadCurrencies } from "./currencies";

  interface Props {
    sdk: PluginSDK;
  }
  let { sdk }: Props = $props();

  // Types
  interface Subscription {
    merchant: string;
    merchant_key: string; // Normalized key for matching (uppercase, fuzzy-grouped)
    amount: number;
    frequency: string;
    interval_days: number;
    occurrence_count: number;
    annual_cost: number;
    ytd_cost: number;
    last_charge: string;
    first_charge: string;
    days_since_last: number;
    is_stale: boolean;
    is_manual: boolean; // True if added via tag, not auto-detected
    descriptions: string[]; // How the bank writes it. Empty if it's only there because of the tag.
  }

  type PluginSettings = {
    subscriptionTag?: string;
    currency?: string;
  };

  interface HiddenSubscription {
    merchant_key: string;
  }

  interface RecentTransaction {
    date: string;
    amount: number;
  }

  // State
  let subscriptions = $state<Subscription[]>([]);
  let hiddenMerchantKeys = $state<Set<string>>(new Set());
  let isLoading = $state(true);
  let showHidden = $state(false);
  let searchQuery = $state("");
  let cursorIndex = $state(0);
  let recentTransactions = $state<RecentTransaction[]>([]);
  let isLoadingTransactions = $state(false);
  let subscriptionTag = $state("subscriptions"); // Default tag for manual subscriptions
  let showSettings = $state(false);
  let tagField = $state(""); // Becomes the tag with Save

  // The same amount in another currency is another subscription.
  let currencies = $state<string[]>([]);
  let chosenCurrency = $state<string | null>(null);
  let currency = $derived(currencies.find(c => c === chosenCurrency) ?? currencies[0]);

  // Refs
  let containerEl = $state<HTMLDivElement | null>(null);
  let searchInputEl = $state<HTMLInputElement | null>(null);

  // Computed
  let visibleSubscriptions = $derived(
    subscriptions.filter(s => {
      const isHidden = hiddenMerchantKeys.has(s.merchant_key);
      if (!showHidden && isHidden) return false;
      if (searchQuery) {
        const query = searchQuery.toLowerCase();
        return s.merchant.toLowerCase().includes(query);
      }
      return true;
    })
  );

  let sortedSubscriptions = $derived(
    [...visibleSubscriptions].sort((a, b) => b.annual_cost - a.annual_cost)
  );

  let activeSubscriptions = $derived(
    subscriptions.filter(s => !hiddenMerchantKeys.has(s.merchant_key) && !s.is_stale)
  );

  let staleSubscriptions = $derived(
    subscriptions.filter(s => !hiddenMerchantKeys.has(s.merchant_key) && s.is_stale)
  );

  let activeCount = $derived(activeSubscriptions.length);

  let staleCount = $derived(staleSubscriptions.length);

  let hiddenCount = $derived(subscriptions.filter(s => hiddenMerchantKeys.has(s.merchant_key)).length);

  let totalAnnualCost = $derived(
    activeSubscriptions.reduce((sum, s) => sum + s.annual_cost, 0)
  );

  let totalMonthlyCost = $derived(totalAnnualCost / 12);

  let totalYTDCost = $derived(
    subscriptions
      .filter(s => !hiddenMerchantKeys.has(s.merchant_key))
      .reduce((sum, s) => sum + s.ytd_cost, 0)
  );

  let selectedSubscription = $derived(sortedSubscriptions[cursorIndex] || null);

  // Lifecycle
  let unsubscribe: (() => void) | null = null;

  onMount(async () => {
    unsubscribe = sdk.onDataRefresh(() => {
      detectSubscriptions();
    });

    // Tables are created by migrations in index.ts - just load data
    await loadSettings();
    await loadHiddenMerchants();
    await detectSubscriptions();

    // Focus container for keyboard nav
    containerEl?.focus();
  });

  onDestroy(() => {
    if (unsubscribe) unsubscribe();
  });

  async function loadSettings() {
    try {
      const saved = await sdk.settings.get<PluginSettings>();
      if (typeof saved.subscriptionTag === "string") {
        subscriptionTag = saved.subscriptionTag;
      }
      if (saved.currency) {
        chosenCurrency = saved.currency;
      }
    } catch (e) {
      // Use default
    }
  }

  // They're saved as a whole.
  async function storeSettings() {
    const settings: PluginSettings = { subscriptionTag };
    if (chosenCurrency) settings.currency = chosenCurrency;
    await sdk.settings.set(settings);
  }

  async function chooseCurrency(chosen: string) {
    chosenCurrency = chosen;
    cursorIndex = 0;
    await detectSubscriptions();
    await storeSettings();
  }

  async function saveSettings() {
    try {
      subscriptionTag = tagField.trim();
      await storeSettings();
      sdk.toast.success("Settings saved");
      showSettings = false;
      // Reload with new tag
      await detectSubscriptions();
    } catch (e) {
      sdk.toast.error("Failed to save settings", e instanceof Error ? e.message : String(e));
    }
  }

  async function loadHiddenMerchants() {
    try {
      const rows = await sdk.query<any>(
        "SELECT merchant_key FROM plugin_subscriptions.subscriptions WHERE hidden_at IS NOT NULL"
      );
      // Query returns arrays, not objects - access by index
      hiddenMerchantKeys = new Set(rows.map(r => r[0] as string).filter(Boolean));
    } catch (e) {
      // Table might not exist yet
    }
  }

  // Get current date for SQL queries (avoids ICU extension dependency)
  function getCurrentDate(): string {
    const now = new Date();
    const pad = (n: number) => String(n).padStart(2, "0");
    return `${now.getFullYear()}-${pad(now.getMonth() + 1)}-${pad(now.getDate())}`;
  }

  function getYearStart(): string {
    const now = new Date();
    return `${now.getFullYear()}-01-01`;
  }

  // Store the SQL for "View SQL" feature
  // Groups by amount + fuzzy description matching to handle merchant name variations
  // (e.g., "Netflix.com Los Gatos CA" vs "NETFLIX.COM NETFLIX.COM CA")
  // Note: Uses parameter placeholders for dates to avoid ICU extension dependency
  function subscriptionSql(inCurrency: string): string {
    return `WITH base_transactions AS (
  SELECT
    ROUND(amount, 2) as norm_amount,
    UPPER(description) as upper_desc,
    description,
    amount,
    transaction_date
  FROM transactions t
  WHERE amount < 0
    AND description IS NOT NULL
    AND description != ''${inCurrency}
    -- Not what only moves between your accounts, such as paying a credit card
    AND NOT EXISTS (
      SELECT 1 FROM transactions o
      WHERE o.amount = -t.amount AND o.account_id <> t.account_id
        AND o.currency IS NOT DISTINCT FROM t.currency
        AND o.transaction_date BETWEEN t.transaction_date - INTERVAL 5 DAY AND t.transaction_date + INTERVAL 5 DAY
    )
),
-- For each amount, find the earliest description as the "canonical" one
canonical_merchants AS (
  SELECT DISTINCT ON (norm_amount)
    norm_amount,
    upper_desc as canonical_desc
  FROM base_transactions
  ORDER BY norm_amount, transaction_date ASC
),
-- Assign each transaction to a merchant group using fuzzy matching
grouped_transactions AS (
  SELECT
    b.norm_amount,
    b.description,
    b.amount,
    b.transaction_date,
    -- Use canonical desc if fuzzy match > 0.7, otherwise use own description
    CASE
      WHEN jaro_winkler_similarity(b.upper_desc, c.canonical_desc) > 0.7
      THEN c.canonical_desc
      ELSE b.upper_desc
    END as merchant_group
  FROM base_transactions b
  LEFT JOIN canonical_merchants c ON b.norm_amount = c.norm_amount
),
merchant_transactions AS (
  SELECT
    merchant_group,
    norm_amount,
    description as merchant,
    amount,
    transaction_date,
    LAG(transaction_date) OVER charges as prev_date,
    LAG(description) OVER charges as prev_merchant
  FROM grouped_transactions
  WINDOW charges AS (PARTITION BY merchant_group, norm_amount ORDER BY transaction_date)
),
merchant_intervals AS (
  SELECT
    merchant_group,
    norm_amount,
    merchant,
    amount,
    transaction_date,
    prev_date,
    prev_merchant,
    DATEDIFF('day', prev_date, transaction_date) as interval_days
  FROM merchant_transactions
  WHERE prev_date IS NOT NULL
),
ytd_spending AS (
  SELECT
    gt.merchant_group,
    gt.norm_amount,
    SUM(ABS(gt.amount)) as ytd_total
  FROM grouped_transactions gt
  WHERE gt.transaction_date >= ?::DATE
  GROUP BY gt.merchant_group, gt.norm_amount
),
merchant_stats AS (
  SELECT
    ARG_MAX(mi.merchant, mi.transaction_date) as merchant,
    mi.merchant_group as merchant_key,
    AVG(ABS(mi.amount)) as avg_amount,
    COUNT(*) + 1 as occurrence_count,
    MEDIAN(mi.interval_days) as avg_interval, -- a skipped month doesn't make it quarterly
    STDDEV(mi.interval_days) as stddev_interval,
    MAX(mi.transaction_date) as last_charge,
    MIN(mi.prev_date) as first_charge,
    COALESCE(MAX(ys.ytd_total), 0) as ytd_cost,
    DATEDIFF('day', MAX(mi.transaction_date), ?::DATE) as days_since_last,
    LIST_DISTINCT(LIST(mi.merchant) || LIST(mi.prev_merchant)) as descriptions
  FROM merchant_intervals mi
  LEFT JOIN ytd_spending ys ON mi.merchant_group = ys.merchant_group AND mi.norm_amount = ys.norm_amount
  GROUP BY mi.merchant_group, mi.norm_amount
  HAVING
    COUNT(*) >= 2
    AND AVG(mi.interval_days) BETWEEN 5 AND 400
    AND STDDEV(mi.interval_days) < AVG(mi.interval_days) * 0.5
)
SELECT * FROM merchant_stats
ORDER BY avg_amount * (365.0 / avg_interval) DESC`;
  }

  // Nothing if there's only one, so that it's as simple as it can be.
  function inCurrency(): string {
    return currencies.length > 1 ? `\n    AND currency = '${currency.replace(/'/g, "''")}'` : "";
  }

  function howOften(days: number): [frequency: string, timesAYear: number] {
    if (days <= 8) return ["weekly", 52];
    if (days <= 16) return ["bi-weekly", 26];
    if (days <= 35) return ["monthly", 12];
    if (days <= 100) return ["quarterly", 4];
    if (days <= 200) return ["semi-annual", 2];
    return ["annual", 1];
  }

  async function detectSubscriptions() {
    isLoading = subscriptions.length === 0; // What's there stays until there's something new
    try {
      currencies = await loadCurrencies(sdk, "transactions");
      // Auto-detected subscriptions
      // Pass current date as parameters to avoid ICU extension dependency
      const today = getCurrentDate();
      const yearStart = getYearStart();
      const rows = await sdk.query<any>(subscriptionSql(inCurrency()), [yearStart, today]);

      const autoDetected: Subscription[] = rows.map((row: any) => {
        const merchant = row[0] as string || "";
        const merchant_key = (row[1] as string) || merchant.toUpperCase();
        const avg_amount = row[2] as number;
        const occurrence_count = row[3] as number;
        const avg_interval = row[4] as number;
        const last_charge = row[6] as string;
        const first_charge = row[7] as string;
        const ytd_cost = row[8] as number;
        const days_since_last = row[9] as number;

        const intervalDays = Math.round(avg_interval);
        const [frequency, timesAYear] = howOften(intervalDays);

        // Consider stale if no charge in 2x the expected interval (or 90 days min)
        const staleThreshold = Math.max(intervalDays * 2, 90);
        const is_stale = days_since_last > staleThreshold;

        return {
          merchant,
          merchant_key,
          amount: Math.round(avg_amount * 100) / 100,
          frequency,
          interval_days: intervalDays,
          occurrence_count,
          annual_cost: Math.round(avg_amount * timesAYear * 100) / 100,
          ytd_cost: Math.round(ytd_cost * 100) / 100,
          last_charge,
          first_charge,
          days_since_last,
          is_stale,
          is_manual: false,
          descriptions: (row[10] as string[]) || [merchant],
        };
      });

      // Tag-based manual subscriptions (if tag is set)
      let manualSubs: Subscription[] = [];
      const tagToUse = typeof subscriptionTag === "string" ? subscriptionTag.trim() : "";
      if (tagToUse) {
        const taggedRows = await sdk.query<any>(`
          WITH tagged_transactions AS (
            SELECT
              UPPER(description) as merchant_key,
              description as merchant,
              ABS(amount) as amount,
              transaction_date,
              LAG(transaction_date) OVER (PARTITION BY UPPER(description) ORDER BY transaction_date) as prev_date
            FROM transactions
            WHERE amount < 0
              AND list_contains(tags, ?)${inCurrency()}
          ),
          with_intervals AS (
            SELECT *,
              DATEDIFF('day', prev_date, transaction_date) as interval_days
            FROM tagged_transactions
            WHERE prev_date IS NOT NULL
          ),
          grouped AS (
            SELECT
              merchant_key,
              FIRST(merchant) as merchant,
              AVG(amount) as avg_amount,
              COUNT(*) + 1 as occurrence_count,
              MEDIAN(interval_days) as avg_interval,
              MAX(transaction_date) as last_charge,
              MIN(prev_date) as first_charge,
              DATEDIFF('day', MAX(transaction_date), ?::DATE) as days_since_last
            FROM with_intervals
            GROUP BY merchant_key
          ),
          ytd AS (
            SELECT
              UPPER(description) as merchant_key,
              SUM(ABS(amount)) as ytd_total
            FROM transactions
            WHERE amount < 0
              AND list_contains(tags, ?)
              AND transaction_date >= ?::DATE${inCurrency()}
            GROUP BY UPPER(description)
          )
          SELECT
            g.merchant,
            g.merchant_key,
            g.avg_amount,
            g.occurrence_count,
            COALESCE(g.avg_interval, 30) as avg_interval,
            g.last_charge,
            g.first_charge,
            COALESCE(y.ytd_total, 0) as ytd_cost,
            g.days_since_last
          FROM grouped g
          LEFT JOIN ytd y ON g.merchant_key = y.merchant_key
          ORDER BY g.avg_amount DESC
        `, [tagToUse, today, tagToUse, yearStart]);

        manualSubs = taggedRows.map((row: any) => {
          const merchant = row[0] as string || "";
          const merchant_key = (row[1] as string) || merchant.toUpperCase();
          const avg_amount = row[2] as number;
          const occurrence_count = row[3] as number;
          const avg_interval = row[4] as number || 30;
          const last_charge = row[5] as string;
          const first_charge = row[6] as string;
          const ytd_cost = row[7] as number;
          const days_since_last = row[8] as number;

          const intervalDays = Math.round(avg_interval);
          const [frequency, timesAYear] = howOften(intervalDays);

          const staleThreshold = Math.max(intervalDays * 2, 90);
          const is_stale = days_since_last > staleThreshold;

          return {
            merchant,
            merchant_key,
            amount: Math.round(avg_amount * 100) / 100,
            frequency,
            interval_days: intervalDays,
            occurrence_count,
            annual_cost: Math.round(avg_amount * timesAYear * 100) / 100,
            ytd_cost: Math.round(ytd_cost * 100) / 100,
            last_charge,
            first_charge,
            days_since_last,
            is_stale,
            is_manual: true,
            descriptions: [],
          };
        });
      }

      // Merge: auto-detected + manual
      // Build sets of manual subscription identifiers for marking
      const manualKeys = new Set(manualSubs.map(s => s.merchant_key));
      const manualAmountFirstWord = new Set(manualSubs.map(s =>
        `${s.amount.toFixed(2)}|${s.merchant.toUpperCase().split(' ')[0]}`
      ));

      // Mark auto-detected ones as "tagged" if they also appear in manual list
      const markedAutoDetected = autoDetected.map(s => {
        const amountFirstWord = `${s.amount.toFixed(2)}|${s.merchant.toUpperCase().split(' ')[0]}`;
        const isAlsoManual = manualKeys.has(s.merchant_key) || manualAmountFirstWord.has(amountFirstWord);
        return { ...s, is_manual: isAlsoManual };
      });

      // Filter manual subs to only those NOT in auto-detected
      const autoKeys = new Set(autoDetected.map(s => s.merchant_key));
      const autoAmountFirstWord = new Set(autoDetected.map(s =>
        `${s.amount.toFixed(2)}|${s.merchant.toUpperCase().split(' ')[0]}`
      ));
      const uniqueManual = manualSubs.filter(s => {
        if (autoKeys.has(s.merchant_key)) return false;
        const amountFirstWord = `${s.amount.toFixed(2)}|${s.merchant.toUpperCase().split(' ')[0]}`;
        if (autoAmountFirstWord.has(amountFirstWord)) return false;
        return true;
      });

      subscriptions = [...markedAutoDetected, ...uniqueManual];
    } catch (e) {
      sdk.toast.error("Failed to detect subscriptions", e instanceof Error ? e.message : String(e));
    } finally {
      isLoading = false;
    }
  }

  // Actions
  async function hideSubscription(sub: Subscription) {
    try {
      await sdk.execute(`
        INSERT INTO plugin_subscriptions.subscriptions (merchant_key, hidden_at)
        VALUES (?, NOW())
        ON CONFLICT (merchant_key) DO UPDATE SET hidden_at = NOW()
      `, [sub.merchant_key]);
      hiddenMerchantKeys = new Set([...hiddenMerchantKeys, sub.merchant_key]);
      sdk.toast.info("Hidden", `"${sub.merchant}" marked as not a subscription`);
    } catch (e) {
      sdk.toast.error("Failed to hide", e instanceof Error ? e.message : String(e));
    }
  }

  async function unhideSubscription(sub: Subscription) {
    try {
      await sdk.execute(`
        DELETE FROM plugin_subscriptions.subscriptions WHERE merchant_key = ?
      `, [sub.merchant_key]);
      const newHidden = new Set(hiddenMerchantKeys);
      newHidden.delete(sub.merchant_key);
      hiddenMerchantKeys = newHidden;
      sdk.toast.info("Restored", `"${sub.merchant}" is visible again`);
    } catch (e) {
      sdk.toast.error("Failed to restore", e instanceof Error ? e.message : String(e));
    }
  }

  // The charges a subscription was found in: the same ones that are counted
  function chargesOf(sub: Subscription): { where: string; params: string[] } {
    const same = sub.descriptions.length > 0
      ? { where: `description IN (${sub.descriptions.map(() => "?").join(", ")}) AND ROUND(amount, 2) = -${sub.amount}`, params: sub.descriptions }
      : { where: "UPPER(description) = ? AND amount < 0", params: [sub.merchant_key] };
    return { ...same, where: `${same.where}${inCurrency()}` };
  }

  async function loadRecentTransactions(sub: Subscription) {
    isLoadingTransactions = true;
    try {
      const { where, params } = chargesOf(sub);
      const rows = await sdk.query<any>(`
        SELECT transaction_date, amount
        FROM transactions
        WHERE ${where}
        ORDER BY transaction_date DESC
        LIMIT 15
      `, params);
      recentTransactions = rows.map((row: any) => ({
        date: row[0] as string,
        amount: row[1] as number,
      }));
    } catch (e) {
      recentTransactions = [];
    } finally {
      isLoadingTransactions = false;
    }
  }

  function quoted(text: string): string {
    return `'${text.replace(/'/g, "''")}'`;
  }

  function viewTransactionsInQuery(sub: Subscription) {
    const { where, params } = chargesOf(sub);
    const left = [...params];
    sdk.openView("query", {
      initialQuery: `SELECT transaction_date, description, amount, tags
FROM transactions
WHERE ${where.replace(/\?/g, () => quoted(left.shift()!))}
ORDER BY transaction_date DESC`
    });
  }

  function viewSQL() {
    const days = [getYearStart(), getCurrentDate()];
    sdk.openView("query", {
      initialQuery: subscriptionSql(inCurrency()).replace(/\?::DATE/g, () => `DATE ${quoted(days.shift()!)}`)
    });
  }

  // Formatting
  function formatCurrency(amount: number): string {
    return sdk.currency.format(amount, currency);
  }

  // "2026-04-01" alone would be read as midnight in London: still March 31 in America.
  function parseDate(value: string): Date {
    return new Date(value.length === 10 ? `${value}T00:00:00` : value);
  }

  function formatDate(dateStr: string): string {
    return parseDate(dateStr).toLocaleDateString("en-US", {
      month: "short",
      day: "numeric",
      year: "numeric",
    });
  }

  function formatFrequency(freq: string): string {
    return freq.charAt(0).toUpperCase() + freq.slice(1);
  }

  // Keyboard navigation
  function handleKeyDown(e: KeyboardEvent) {
    // Ignore if typing in search
    if (document.activeElement === searchInputEl) {
      if (e.key === "Escape") {
        searchQuery = "";
        searchInputEl?.blur();
        containerEl?.focus();
      }
      return;
    }

    if (e.metaKey || e.ctrlKey || e.altKey) return; // Those belong to the app
    const sub = selectedSubscription;

    switch (e.key) {
      case "j":
      case "ArrowDown":
        e.preventDefault();
        cursorIndex = Math.min(cursorIndex + 1, sortedSubscriptions.length - 1);
        break;
      case "k":
      case "ArrowUp":
        e.preventDefault();
        cursorIndex = Math.max(cursorIndex - 1, 0);
        break;
      case "Enter":
        if (sub) {
          e.preventDefault();
          viewTransactionsInQuery(sub);
        }
        break;
      case "h":
        if (sub) {
          e.preventDefault();
          if (hiddenMerchantKeys.has(sub.merchant_key)) {
            unhideSubscription(sub);
          } else {
            hideSubscription(sub);
          }
        }
        break;
      case "/":
        e.preventDefault();
        searchInputEl?.focus();
        break;
      case "Escape":
        searchQuery = "";
        break;
    }
  }

  // Keep cursor in bounds when list changes
  $effect(() => {
    if (cursorIndex >= sortedSubscriptions.length) {
      cursorIndex = Math.max(0, sortedSubscriptions.length - 1);
    }
  });

  // Load recent transactions when selection changes
  $effect(() => {
    if (selectedSubscription) {
      loadRecentTransactions(selectedSubscription);
    } else {
      recentTransactions = [];
    }
  });
</script>

<div
  class="subscriptions-view"
  bind:this={containerEl}
  onkeydown={handleKeyDown}
  tabindex="-1"
  role="application"
>
  <!-- Header -->
  <header class="header">
    <div class="title-row">
      <h1 class="title">Subscriptions</h1>
      {#if !isLoading}
        <span class="count-badge">{activeCount} active</span>
        {#if staleCount > 0}
          <span class="stale-badge">{staleCount} inactive</span>
        {/if}
        {#if hiddenCount > 0}
          <span class="hidden-badge">{hiddenCount} hidden</span>
        {/if}
      {/if}
      <CurrencyTabs {currencies} current={currency} onchoose={chooseCurrency} />
      <div class="header-spacer"></div>
      <button class="settings-btn" onclick={() => { tagField = subscriptionTag; showSettings = true; }} title="Settings">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <circle cx="12" cy="12" r="3"/>
          <path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"/>
        </svg>
      </button>
      <button class="refresh-btn" onclick={() => detectSubscriptions()} disabled={isLoading}>
        Refresh
      </button>
    </div>

    {#if !isLoading && subscriptions.length > 0}
      <div class="hero-cards">
        <div class="hero-card">
          <span class="hero-label">Est. Monthly</span>
          <span class="hero-value">{formatCurrency(totalMonthlyCost)}</span>
        </div>
        <div class="hero-card">
          <span class="hero-label">Est. Annual</span>
          <span class="hero-value">{formatCurrency(totalAnnualCost)}</span>
        </div>
        <div class="hero-card">
          <span class="hero-label">YTD Actual</span>
          <span class="hero-value">{formatCurrency(totalYTDCost)}</span>
        </div>
        <button class="sql-link" onclick={viewSQL}>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
            <polyline points="14 2 14 8 20 8"/>
            <line x1="16" y1="13" x2="8" y2="13"/>
            <line x1="16" y1="17" x2="8" y2="17"/>
          </svg>
          View SQL
        </button>
      </div>
    {/if}
  </header>

  <!-- Filter Bar -->
  <div class="filter-bar">
    <div class="search-container">
      <span class="search-icon">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <circle cx="11" cy="11" r="8"/>
          <path d="M21 21l-4.35-4.35"/>
        </svg>
      </span>
      <input
        type="text"
        class="search-input"
        placeholder="Search subscriptions... (/ to focus)"
        bind:value={searchQuery}
        bind:this={searchInputEl}
      />
      {#if searchQuery}
        <button class="clear-search" onclick={() => { searchQuery = ""; containerEl?.focus(); }}>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="6" x2="6" y2="18"/>
            <line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      {/if}
    </div>
    <button
      class="filter-toggle"
      class:active={showHidden}
      onclick={() => showHidden = !showHidden}
    >
      <span class="toggle-track">
        <span class="toggle-thumb"></span>
      </span>
      <span class="toggle-label">Show hidden</span>
    </button>
  </div>

  <!-- Main Content -->
  <div class="main-content">
    {#if isLoading}
      <div class="loading">
        <div class="spinner"></div>
        <span>Analyzing transactions...</span>
      </div>
    {:else if sortedSubscriptions.length === 0}
      <div class="empty">
        {#if searchQuery}
          <p class="empty-message">No subscriptions matching "{searchQuery}"</p>
        {:else}
          <p class="empty-message">No recurring subscriptions detected.</p>
          <p class="empty-hint">Subscriptions are found by analyzing transaction patterns.</p>
        {/if}
      </div>
    {:else}
      <div class="split-view">
        <!-- Table -->
        <div class="table-container">
          <table class="table">
            <thead>
              <tr>
                <th class="col-merchant">Merchant</th>
                <th class="col-amount">Amount</th>
                <th class="col-frequency">Frequency</th>
                <th class="col-annual">Est. Annual</th>
              </tr>
            </thead>
            <tbody>
              {#each sortedSubscriptions as sub, i}
                {@const isHidden = hiddenMerchantKeys.has(sub.merchant_key)}
                <tr
                  class:selected={i === cursorIndex}
                  class:hidden={isHidden}
                  class:stale={sub.is_stale && !isHidden}
                  class:manual={sub.is_manual}
                  onclick={() => cursorIndex = i}
                  ondblclick={() => viewTransactionsInQuery(sub)}
                >
                  <td class="col-merchant">
                    <span class="merchant-name">{sub.merchant}</span>
                    {#if sub.is_manual}
                      <span class="manual-indicator" title="Added via '{subscriptionTag}' tag">Manual</span>
                    {/if}
                    {#if sub.is_stale && !isHidden}
                      <span class="stale-indicator" title="No charge in {sub.days_since_last} days">Inactive?</span>
                    {/if}
                  </td>
                  <td class="col-amount">{formatCurrency(sub.amount)}</td>
                  <td class="col-frequency">
                    <span class="frequency-badge">{sub.frequency}</span>
                  </td>
                  <td class="col-annual">{formatCurrency(sub.annual_cost)}</td>
                </tr>
              {/each}
            </tbody>
          </table>
        </div>

        <!-- Sidebar -->
        <aside class="sidebar">
          {#if selectedSubscription}
            {@const sub = selectedSubscription}
            {@const isHidden = hiddenMerchantKeys.has(sub.merchant_key)}
            <div class="sidebar-section">
              <h3 class="sidebar-title">Selected</h3>
              <div class="detail-card">
                <div class="detail-merchant">{sub.merchant}</div>
                {#if isHidden}
                  <span class="hidden-indicator">Hidden</span>
                {/if}
              </div>
            </div>

            <div class="sidebar-section">
              <div class="detail-row">
                <span class="detail-label">Amount</span>
                <span class="detail-value">{formatCurrency(sub.amount)}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Frequency</span>
                <span class="detail-value">{formatFrequency(sub.frequency)}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Est. Annual</span>
                <span class="detail-value cost">{formatCurrency(sub.annual_cost)}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">YTD Actual</span>
                <span class="detail-value">{formatCurrency(sub.ytd_cost)}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Last Charge</span>
                <span class="detail-value">{formatDate(sub.last_charge)}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">First Seen</span>
                <span class="detail-value">{formatDate(sub.first_charge)}</span>
              </div>
              <div class="detail-row">
                <span class="detail-label">Occurrences</span>
                <span class="detail-value">{sub.occurrence_count}</span>
              </div>
              {#if sub.is_stale}
                <div class="stale-warning">
                  <span class="warning-icon">⚠️</span>
                  <span>No charge in {sub.days_since_last} days - may be cancelled</span>
                </div>
              {/if}
            </div>

            <!-- Recent Transactions Preview -->
            <div class="sidebar-section">
              <h3 class="sidebar-title">Recent Charges</h3>
              {#if isLoadingTransactions}
                <div class="transactions-loading">Loading...</div>
              {:else if recentTransactions.length === 0}
                <div class="transactions-empty">No transactions found</div>
              {:else}
                <div class="transactions-list">
                  {#each recentTransactions as txn}
                    <div class="transaction-row">
                      <span class="txn-date">{formatDate(txn.date)}</span>
                      <span class="txn-amount">{formatCurrency(Math.abs(txn.amount))}</span>
                    </div>
                  {/each}
                </div>
                <button class="view-all-link" onclick={() => viewTransactionsInQuery(sub)}>
                  View all in Query Editor →
                </button>
              {/if}
            </div>

            <div class="sidebar-section sidebar-actions">
              {#if isHidden}
                <button class="action-btn" onclick={() => unhideSubscription(sub)}>
                  Restore
                </button>
              {:else}
                <button class="action-btn" onclick={() => hideSubscription(sub)}>
                  Hide (Not a Subscription)
                </button>
              {/if}
            </div>
          {:else}
            <div class="sidebar-empty">
              <p>Select a subscription to see details</p>
            </div>
          {/if}
        </aside>
      </div>
    {/if}
  </div>

  <!-- Keyboard Hints -->
  <footer class="keyboard-hints">
    <span class="hint"><kbd>j</kbd><kbd>k</kbd> nav</span>
    <span class="hint"><kbd>Enter</kbd> query</span>
    <span class="hint"><kbd>h</kbd> hide/restore</span>
    <span class="hint"><kbd>/</kbd> search</span>
  </footer>
</div>

<!-- Settings Modal -->
{#if showSettings}
  <!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
  <div class="modal-backdrop" onclick={() => showSettings = false}>
    <!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
    <div class="modal" onclick={(e) => e.stopPropagation()}>
      <h3>Subscriptions Settings</h3>

      <div class="settings-section">
        <label class="setting-label">
          <span class="setting-title">Manual Subscription Tag</span>
          <span class="setting-desc">
            Transactions tagged with this tag will be included as subscriptions, even if not auto-detected.
            This is useful for irregular subscriptions or services that don't have consistent billing patterns.
          </span>
          <input
            type="text"
            class="setting-input"
            bind:value={tagField}
            placeholder="subscriptions"
          />
        </label>
        <p class="setting-hint">
          To manually add a subscription: Tag any transaction with "{tagField}" in the main Transactions view.
          Once you have 2+ charges with the same description and this tag, it will appear here.
        </p>
      </div>

      <div class="modal-actions">
        <button class="btn secondary" onclick={() => showSettings = false}>
          Cancel
        </button>
        <button class="btn primary" onclick={saveSettings}>
          Save
        </button>
      </div>
    </div>
  </div>
{/if}

<style>
  .subscriptions-view {
    height: 100%;
    display: flex;
    flex-direction: column;
    background: var(--bg-primary);
    color: var(--text-primary);
    font-family: var(--font-sans, system-ui, -apple-system, sans-serif);
    outline: none;
  }

  /* Header */
  .header {
    padding: var(--spacing-md, 12px) var(--spacing-lg, 16px);
    background: var(--bg-secondary);
    border-bottom: 1px solid var(--border-primary);
  }

  .title-row {
    display: flex;
    align-items: center;
    gap: var(--spacing-md, 12px);
  }

  .title {
    font-size: 16px;
    font-weight: 600;
    color: var(--text-primary);
    margin: 0;
  }

  .count-badge {
    font-size: 11px;
    font-weight: 500;
    color: var(--accent-primary);
    padding: 2px 8px;
    background: color-mix(in srgb, var(--accent-primary) 10%, transparent);
    border-radius: 10px;
  }

  .hidden-badge {
    font-size: 11px;
    font-weight: 500;
    color: var(--text-muted);
    padding: 2px 8px;
    background: var(--bg-tertiary);
    border-radius: 10px;
  }

  .stale-badge {
    font-size: 11px;
    font-weight: 500;
    color: var(--accent-warning, #f0a020);
    padding: 2px 8px;
    background: color-mix(in srgb, var(--accent-warning) 15%, transparent);
    border-radius: 10px;
  }

  /* Hero Cards */
  .hero-cards {
    display: flex;
    align-items: center;
    gap: var(--spacing-md, 12px);
    margin-top: var(--spacing-md, 12px);
  }

  .hero-card {
    background: var(--bg-tertiary);
    border: 1px solid var(--border-primary);
    border-radius: 8px;
    padding: var(--spacing-sm, 8px) var(--spacing-md, 12px);
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  .hero-label {
    font-size: 10px;
    font-weight: 600;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .hero-value {
    font-size: 18px;
    font-weight: 600;
    color: var(--text-primary);
    font-family: var(--font-mono, monospace);
  }

  .sql-link {
    display: flex;
    align-items: center;
    gap: 6px;
    margin-left: auto;
    padding: 6px 10px;
    background: transparent;
    border: 1px solid var(--border-primary);
    border-radius: 4px;
    color: var(--text-muted);
    font-size: 12px;
    cursor: pointer;
    transition: all 0.15s;
  }

  .sql-link:hover {
    background: var(--bg-tertiary);
    color: var(--accent-primary);
    border-color: var(--accent-primary);
  }

  .header-spacer {
    flex: 1;
  }

  .refresh-btn {
    padding: 4px 10px;
    background: var(--bg-tertiary);
    color: var(--text-secondary);
    border: 1px solid var(--border-primary);
    border-radius: 4px;
    font-size: 12px;
    font-weight: 500;
    cursor: pointer;
  }

  .refresh-btn:hover:not(:disabled) {
    background: var(--bg-secondary);
    color: var(--text-primary);
  }

  .refresh-btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  /* Filter Bar */
  .filter-bar {
    display: flex;
    align-items: center;
    gap: var(--spacing-sm, 8px);
    padding: var(--spacing-sm, 8px);
    background: var(--bg-primary);
    border-bottom: 1px solid var(--border-primary);
  }

  .search-container {
    flex: 1;
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 0 12px;
    height: 36px;
    background: var(--bg-secondary);
    border: 1px solid var(--border-primary);
    border-radius: 6px;
  }

  .search-container:focus-within {
    border-color: var(--accent-primary);
  }

  .search-icon {
    color: var(--text-muted);
    display: flex;
    align-items: center;
  }

  .search-input {
    flex: 1;
    background: transparent;
    border: none;
    color: var(--text-primary);
    font-size: 14px;
    outline: none;
  }

  .search-input::placeholder {
    color: var(--text-muted);
  }

  .clear-search {
    background: none;
    border: none;
    color: var(--text-muted);
    cursor: pointer;
    padding: 4px;
    display: flex;
    align-items: center;
  }

  .clear-search:hover {
    color: var(--text-primary);
  }

  .filter-toggle {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 0 12px;
    height: 36px;
    background: var(--bg-secondary);
    border: 1px solid var(--border-primary);
    border-radius: 6px;
    cursor: pointer;
  }

  .filter-toggle:hover {
    border-color: var(--text-muted);
  }

  .filter-toggle.active {
    background: var(--accent-primary);
    border-color: var(--accent-primary);
  }

  .toggle-track {
    width: 28px;
    height: 16px;
    background: var(--bg-tertiary);
    border-radius: 8px;
    position: relative;
  }

  .filter-toggle.active .toggle-track {
    background: rgba(255, 255, 255, 0.3);
  }

  .toggle-thumb {
    position: absolute;
    top: 2px;
    left: 2px;
    width: 12px;
    height: 12px;
    background: var(--text-muted);
    border-radius: 50%;
    transition: left 0.2s;
  }

  .filter-toggle.active .toggle-thumb {
    left: 14px;
    background: white;
  }

  .toggle-label {
    font-size: 12px;
    color: var(--text-secondary);
    font-weight: 500;
  }

  .filter-toggle.active .toggle-label {
    color: var(--on-accent, white);
  }

  /* Main Content */
  .main-content {
    flex: 1;
    overflow: hidden;
    display: flex;
    flex-direction: column;
  }

  .loading, .empty {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: var(--text-muted);
    gap: var(--spacing-md, 12px);
  }

  .spinner {
    width: 24px;
    height: 24px;
    border: 2px solid var(--border-primary);
    border-top-color: var(--accent-primary);
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }

  @keyframes spin {
    to { transform: rotate(360deg); }
  }

  .empty-message {
    font-size: 14px;
    margin: 0;
  }

  .empty-hint {
    font-size: 12px;
    margin: 0;
  }

  /* Split View */
  .split-view {
    flex: 1;
    display: flex;
    overflow: hidden;
  }

  /* Table */
  .table-container {
    flex: 1;
    overflow-y: auto;
    min-width: 0;
  }

  .table {
    width: 100%;
    border-collapse: collapse;
    font-size: 13px;
  }

  .table thead {
    position: sticky;
    top: 0;
    background: var(--bg-secondary);
    z-index: 1;
  }

  .table th {
    text-align: left;
    padding: var(--spacing-sm, 8px) var(--spacing-md, 12px);
    font-size: 11px;
    font-weight: 600;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.5px;
    border-bottom: 2px solid var(--border-primary);
  }

  .table td {
    padding: var(--spacing-sm, 8px) var(--spacing-md, 12px);
    border-bottom: 1px solid var(--border-primary);
  }

  .table tbody tr {
    cursor: pointer;
  }

  .table tbody tr:hover {
    background: var(--bg-secondary);
  }

  .table tbody tr.selected {
    background: var(--bg-active, color-mix(in srgb, var(--accent-primary) 10%, transparent));
  }

  .table tbody tr.hidden {
    opacity: 0.5;
  }

  .table tbody tr.stale {
    opacity: 0.7;
  }

  .table tbody tr.stale .merchant-name {
    color: var(--text-secondary);
  }

  /* Column widths for alignment */
  .col-merchant {
    width: 45%;
    min-width: 200px;
  }

  .col-amount {
    width: 15%;
    min-width: 100px;
  }

  .col-frequency {
    width: 15%;
    min-width: 100px;
  }

  .col-annual {
    width: 15%;
    min-width: 100px;
  }

  th.col-amount, th.col-annual,
  td.col-amount, td.col-annual {
    text-align: right;
    font-family: var(--font-mono, monospace);
    white-space: nowrap;
  }

  td.col-frequency {
    white-space: nowrap;
  }

  .merchant-name {
    font-weight: 500;
    color: var(--text-primary);
  }

  .stale-indicator {
    display: inline-block;
    margin-left: 8px;
    font-size: 10px;
    font-weight: 500;
    color: var(--accent-warning, #f0a020);
    background: color-mix(in srgb, var(--accent-warning) 15%, transparent);
    padding: 2px 6px;
    border-radius: 4px;
    vertical-align: middle;
  }

  .frequency-badge {
    display: inline-block;
    padding: 2px 6px;
    background: var(--bg-tertiary);
    color: var(--accent-primary);
    font-size: 10px;
    font-weight: 600;
    border-radius: 4px;
    text-transform: uppercase;
  }

  /* Sidebar */
  .sidebar {
    width: 280px;
    background: var(--bg-secondary);
    border-left: 1px solid var(--border-primary);
    display: flex;
    flex-direction: column;
    overflow-y: auto;
  }

  .sidebar-section {
    padding: var(--spacing-md, 12px);
    border-bottom: 1px solid var(--border-primary);
  }

  .sidebar-section:last-child {
    border-bottom: none;
  }

  .sidebar-title {
    font-size: 11px;
    font-weight: 600;
    color: var(--text-muted);
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin: 0 0 var(--spacing-sm, 8px) 0;
  }

  .detail-card {
    display: flex;
    align-items: center;
    gap: var(--spacing-sm, 8px);
  }

  .detail-merchant {
    font-size: 14px;
    font-weight: 600;
    color: var(--text-primary);
    word-break: break-word;
  }

  .hidden-indicator {
    font-size: 10px;
    color: var(--text-muted);
    background: var(--bg-tertiary);
    padding: 2px 6px;
    border-radius: 4px;
  }

  .detail-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 4px 0;
  }

  .detail-label {
    font-size: 12px;
    color: var(--text-muted);
  }

  .detail-value {
    font-size: 12px;
    color: var(--text-primary);
    font-family: var(--font-mono, monospace);
  }

  .detail-value.cost {
    color: var(--accent-danger, #f85149);
    font-weight: 600;
  }

  .stale-warning {
    display: flex;
    align-items: flex-start;
    gap: 6px;
    margin-top: var(--spacing-sm, 8px);
    padding: var(--spacing-sm, 8px);
    background: color-mix(in srgb, var(--accent-warning) 10%, transparent);
    border: 1px solid color-mix(in srgb, var(--accent-warning) 30%, transparent);
    border-radius: 4px;
    font-size: 11px;
    color: var(--accent-warning, #f0a020);
    line-height: 1.4;
  }

  .stale-warning .warning-icon {
    flex-shrink: 0;
  }

  /* Recent Transactions Preview */
  .transactions-loading,
  .transactions-empty {
    font-size: 12px;
    color: var(--text-muted);
    padding: var(--spacing-sm, 8px) 0;
  }

  .transactions-list {
    display: flex;
    flex-direction: column;
    gap: 2px;
    max-height: 200px;
    overflow-y: auto;
  }

  .transaction-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 4px 0;
    font-size: 11px;
    border-bottom: 1px solid var(--border-primary);
  }

  .transaction-row:last-child {
    border-bottom: none;
  }

  .txn-date {
    color: var(--text-muted);
  }

  .txn-amount {
    font-family: var(--font-mono, monospace);
    color: var(--text-primary);
  }

  .view-all-link {
    display: block;
    width: 100%;
    margin-top: var(--spacing-sm, 8px);
    padding: 6px 0;
    background: none;
    border: none;
    color: var(--accent-primary);
    font-size: 11px;
    cursor: pointer;
    text-align: center;
  }

  .view-all-link:hover {
    text-decoration: underline;
  }

  .sidebar-actions {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-sm, 8px);
  }

  .action-btn {
    width: 100%;
    padding: 8px 12px;
    border-radius: 4px;
    font-size: 12px;
    font-weight: 500;
    cursor: pointer;
    border: 1px solid var(--border-primary);
    background: var(--bg-tertiary);
    color: var(--text-primary);
    transition: all 0.15s;
  }

  .action-btn:hover {
    background: var(--bg-primary);
  }

  .action-btn.primary {
    background: var(--accent-primary);
    border-color: var(--accent-primary);
    color: var(--bg-primary);
  }

  .action-btn.primary:hover {
    opacity: 0.9;
  }

  .sidebar-empty {
    padding: var(--spacing-lg, 16px);
    text-align: center;
    color: var(--text-muted);
    font-size: 12px;
  }

  /* Keyboard Hints */
  .keyboard-hints {
    display: flex;
    align-items: center;
    gap: var(--spacing-lg, 16px);
    padding: var(--spacing-sm, 8px) var(--spacing-md, 12px);
    background: var(--bg-secondary);
    border-top: 1px solid var(--border-primary);
    font-size: 11px;
    color: var(--text-muted);
  }

  .hint {
    display: flex;
    align-items: center;
    gap: 4px;
  }

  .hint kbd {
    display: inline-block;
    padding: 2px 5px;
    background: var(--bg-primary);
    border: 1px solid var(--border-primary);
    border-radius: 3px;
    font-family: var(--font-mono, monospace);
    font-size: 10px;
  }

  /* Settings button */
  .settings-btn {
    background: none;
    border: 1px solid var(--border-primary);
    border-radius: 4px;
    padding: 6px 8px;
    cursor: pointer;
    color: var(--text-secondary);
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.15s;
  }

  .settings-btn:hover {
    background: var(--bg-tertiary);
    color: var(--text-primary);
  }

  /* Manual subscription indicator */
  .manual-indicator {
    display: inline-block;
    margin-left: 8px;
    padding: 2px 6px;
    background: var(--accent-primary);
    color: var(--on-accent, white);
    border-radius: 3px;
    font-size: 9px;
    font-weight: 600;
    text-transform: uppercase;
    opacity: 0.8;
  }

  /* Settings Modal */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.5);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
  }

  .modal {
    background: var(--bg-secondary);
    border: 1px solid var(--border-primary);
    border-radius: 8px;
    padding: var(--spacing-lg, 16px);
    width: 450px;
    max-width: 95vw;
    max-height: 85vh;
    overflow-y: auto;
  }

  .modal h3 {
    margin: 0 0 var(--spacing-md, 12px) 0;
    font-size: 16px;
    font-weight: 600;
  }

  .settings-section {
    margin-bottom: var(--spacing-md, 12px);
  }

  .setting-label {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-xs, 4px);
  }

  .setting-title {
    font-size: 13px;
    font-weight: 500;
    color: var(--text-primary);
  }

  .setting-desc {
    font-size: 11px;
    color: var(--text-muted);
    line-height: 1.4;
    margin-bottom: var(--spacing-sm, 8px);
  }

  .setting-input {
    padding: 8px;
    background: var(--bg-primary);
    border: 1px solid var(--border-primary);
    border-radius: 4px;
    color: var(--text-primary);
    font-size: 13px;
  }

  .setting-input:focus {
    outline: none;
    border-color: var(--accent-primary);
  }

  .setting-hint {
    font-size: 11px;
    color: var(--text-muted);
    background: var(--bg-tertiary);
    padding: var(--spacing-sm, 8px);
    border-radius: 4px;
    margin-top: var(--spacing-sm, 8px);
    line-height: 1.4;
  }

  .modal-actions {
    display: flex;
    justify-content: flex-end;
    gap: var(--spacing-sm, 8px);
    margin-top: var(--spacing-lg, 16px);
  }

  .btn {
    padding: 8px 16px;
    border-radius: 4px;
    font-size: 13px;
    font-weight: 500;
    cursor: pointer;
    border: none;
    transition: all 0.15s ease;
  }

  .btn.primary {
    background: var(--accent-primary);
    color: var(--on-accent, white);
  }

  .btn.primary:hover {
    opacity: 0.9;
  }

  .btn.secondary {
    background: var(--bg-tertiary);
    border: 1px solid var(--border-primary);
    color: var(--text-primary);
  }

  .btn.secondary:hover {
    background: var(--bg-primary);
  }
</style>
