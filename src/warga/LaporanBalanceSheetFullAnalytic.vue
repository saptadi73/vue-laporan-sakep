<template>
  <div class="p-6 bg-gray-50 min-h-screen">
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">Laporan Balance Sheet (Full) - Analytic</h1>
      <p class="text-gray-600 mt-2">Struktur: Asset, Liability, Equity, Income, Expense dengan Analytic</p>
    </div>

    <!-- Filter Form -->
    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
      <h2 class="text-xl font-semibold text-gray-800 mb-4">Filter Laporan</h2>
      <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Perusahaan</label>
          <select v-model.number="filters.company_id" @change="onCompanyChange" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent">
            <option value="" disabled>Pilih Perusahaan</option>
            <option v-for="c in companies" :key="c.id" :value="c.id">{{ c.name }}</option>
          </select>
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Analytic Account</label>
          <select multiple v-model="filters.analytic_account_ids" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent">
            <option v-for="a in analyticAccounts" :key="a.id" :value="a.id">{{ a.name }}</option>
          </select>
          <small class="text-gray-500">(Bisa pilih lebih dari satu)</small>
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Tanggal Awal</label>
          <input v-model="filters.date_from" type="date" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" />
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Tanggal Akhir</label>
          <input v-model="filters.date_to" type="date" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" />
        </div>
      </div>
      <div class="mt-4 flex gap-3">
        <button @click="fetchReport" :disabled="loading || !filters.company_id || !filters.analytic_account_ids.length || !filters.date_from || !filters.date_to" class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:bg-gray-400 disabled:cursor-not-allowed transition-colors">
          <span v-if="loading">Loading...</span>
          <span v-else>Tampilkan Laporan</span>
        </button>
        <button @click="resetFilters" class="px-6 py-2 bg-gray-500 text-white rounded-lg hover:bg-gray-600 transition-colors">Reset</button>
      </div>
    </div>

    <div v-if="error" class="bg-red-50 border border-red-200 rounded-lg p-4 mb-6">
      <p class="text-red-800">{{ error }}</p>
    </div>

    <!-- Report Content -->
    <div v-if="report && !loading" class="space-y-6">
      <div class="bg-white rounded-lg shadow-md p-8">
        <div class="text-center border-b-2 border-gray-300 pb-4 mb-4">
          <h2 class="text-2xl font-bold text-gray-900 uppercase">{{ report.company.name }}</h2>
          <h3 class="text-xl font-semibold text-gray-700 mt-2">LAPORAN POSISI KEUANGAN (NERACA) - ANALYTIC</h3>
          <p class="text-gray-600 mt-2">Periode: {{ formatDate(report.filters.date_from) }} s/d {{ formatDate(report.filters.date_to) }}</p>
          <p class="text-sm text-gray-500 mt-1">Analytic: {{ report.filters.analytic_account_name }}</p>
        </div>
      </div>

      <!-- Sections -->
      <SectionBlock title="ASSET" color="blue" section="assets" :block="report.assets" :expanded="expanded" @toggle-group="toggleGroup" @toggle-account="toggleAccount" @toggle-transactions="toggleTransactions" :is-group-expanded="isGroupExpanded" :is-account-expanded="isAccountExpanded" :is-transactions-expanded="isTransactionsExpanded" :format-currency="formatCurrency" :format-date="formatDate" />

      <SectionBlock title="LIABILITY" color="orange" section="liabilities" :block="report.liabilities" :expanded="expanded" @toggle-group="toggleGroup" @toggle-account="toggleAccount" @toggle-transactions="toggleTransactions" :is-group-expanded="isGroupExpanded" :is-account-expanded="isAccountExpanded" :is-transactions-expanded="isTransactionsExpanded" :format-currency="formatCurrency" :format-date="formatDate" />

      <SectionBlock title="EQUITY" color="green" section="equity" :block="report.equity" :expanded="expanded" @toggle-group="toggleGroup" @toggle-account="toggleAccount" @toggle-transactions="toggleTransactions" :is-group-expanded="isGroupExpanded" :is-account-expanded="isAccountExpanded" :is-transactions-expanded="isTransactionsExpanded" :format-currency="formatCurrency" :format-date="formatDate" />

      <!-- Income & Expense (Analytic) -->
      <div class="bg-white rounded-lg shadow-md overflow-hidden">
        <div class="bg-purple-900 text-white px-6 py-4">
          <h3 class="text-2xl font-bold uppercase">PROFIT &amp; LOSS (Analytic)</h3>
        </div>
        <div class="divide-y divide-gray-300">
          <div class="bg-purple-100 border-t-2 border-purple-300">
            <div class="px-6 py-3 text-gray-900 font-bold">Pendapatan (Income)</div>
            <div class="px-6 pb-4">
              <template v-for="grp in report.income.groups" :key="'inc-' + grp.group_id">
                <GroupBlock :group="grp" section="income" color="purple" :expanded="expanded" @toggle-group="toggleGroup" @toggle-account="toggleAccount" @toggle-transactions="toggleTransactions" :is-group-expanded="isGroupExpanded" :is-account-expanded="isAccountExpanded" :is-transactions-expanded="isTransactionsExpanded" :format-currency="formatCurrency" :format-date="formatDate" />
              </template>
            </div>
          </div>
          <div class="bg-pink-100 border-t-2 border-pink-300">
            <div class="px-6 py-3 text-gray-900 font-bold">Biaya (Expense)</div>
            <div class="px-6 pb-4">
              <template v-for="grp in report.expense.groups" :key="'exp-' + grp.group_id">
                <GroupBlock :group="grp" section="expense" color="pink" :expanded="expanded" @toggle-group="toggleGroup" @toggle-account="toggleAccount" @toggle-transactions="toggleTransactions" :is-group-expanded="isGroupExpanded" :is-account-expanded="isAccountExpanded" :is-transactions-expanded="isTransactionsExpanded" :format-currency="formatCurrency" :format-date="formatDate" />
              </template>
            </div>
          </div>
        </div>
        <div class="bg-purple-50 px-6 py-4 border-t">
          <div class="flex items-center justify-between">
            <div class="text-gray-800 font-semibold">Net Profit/Loss (Analytic)</div>
            <div :class="pnlNet >= 0 ? 'text-green-700' : 'text-red-700'" class="text-xl font-bold">{{ formatCurrency(pnlNet) }}</div>
          </div>
        </div>
      </div>

      <!-- Summary -->
      <div class="bg-white rounded-lg shadow-md p-6">
        <h3 class="text-xl font-bold text-gray-800 mb-4">Ringkasan</h3>
        <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
          <div class="bg-blue-50 p-4 rounded-lg">
            <p class="text-sm text-gray-600">Aset (Ending)</p>
            <p class="text-2xl font-bold text-blue-700">{{ formatCurrency(assetsEnd) }}</p>
          </div>
          <div class="bg-orange-50 p-4 rounded-lg">
            <p class="text-sm text-gray-600">Liabilitas (Ending)</p>
            <p class="text-2xl font-bold text-orange-700">{{ formatCurrency(liabilitiesEnd) }}</p>
          </div>
          <div class="bg-green-50 p-4 rounded-lg">
            <p class="text-sm text-gray-600">Ekuitas (Ending)</p>
            <p class="text-2xl font-bold text-green-700">{{ formatCurrency(equityEnd) }}</p>
          </div>
          <div :class="[pnlNet >= 0 ? 'bg-purple-50' : 'bg-pink-50', 'p-4', 'rounded-lg']">
            <p class="text-sm text-gray-600">Profit/Loss (Net)</p>
            <p :class="['text-2xl', 'font-bold', pnlNet >= 0 ? 'text-green-700' : 'text-red-700']">{{ formatCurrency(pnlNet) }}</p>
          </div>
        </div>
        <div class="mt-4 p-4 rounded-lg" :class="isBalanced ? 'bg-green-100' : 'bg-red-100'">
          <div class="flex items-center justify-between">
            <p class="font-semibold" :class="isBalanced ? 'text-green-800' : 'text-red-800'">Status: {{ isBalanced ? 'Balanced ✓' : 'Not Balanced ✗' }}</p>
            <p v-if="!isBalanced" class="text-red-800">Difference: {{ formatCurrency(difference) }}</p>
          </div>
        </div>
      </div>

      <div class="flex gap-3 justify-end">
        <button @click="printReport" class="px-6 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors">Print Laporan</button>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';
import { BASE_URL } from '../base.url.utils';
import SectionBlock from './components/SectionBlock.vue';
import GroupBlock from './components/GroupBlock.vue';

export default {
  name: 'LaporanBalanceSheetFullAnalytic',
  components: { SectionBlock, GroupBlock },
  data() {
    return {
      filters: { company_id: 1, analytic_account_ids: [], date_from: '', date_to: '' },
      companies: [],
      analyticAccounts: [],
      report: null,
      loading: false,
      error: null,
      expanded: {
        groups: { assets: new Set(), liabilities: new Set(), equity: new Set(), income: new Set(), expense: new Set() },
        accounts: { assets: new Map(), liabilities: new Map(), equity: new Map(), income: new Map(), expense: new Map() },
        transactions: new Map()
      }
    };
  },
  mounted() {
    const now = new Date(); const currentYear = now.getFullYear();
    this.filters.date_from = `${currentYear}-01-01`;
    this.filters.date_to = `${currentYear}-12-31`;
    this.fetchFilterOptions();
  },
  methods: {
    async fetchFilterOptions() {
      try {
        const companyId = this.filters.company_id || 1;
        const payload = { company_id: companyId };
        const res = await axios.post(`${BASE_URL}api/balance_sheet/filter_options/by_company`, payload, {
          headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${localStorage.getItem('token')}` }
        });
        if (res.data.status === 'success') {
          this.companies = res.data.companies.items || [];
          this.analyticAccounts = res.data.analytic_accounts.items || [];
          this.filters.company_id = companyId;
          // default select first analytic for current company
          const analyticsForCompany = this.analyticAccounts.filter(a => a.company_id === this.filters.company_id);
          if (analyticsForCompany.length) {
            this.filters.analytic_account_ids = [analyticsForCompany[0].id];
          } else if (this.analyticAccounts.length) {
            this.filters.analytic_account_ids = [this.analyticAccounts[0].id];
          } else {
            this.filters.analytic_account_ids = [];
          }
        }
      } catch (err) {
        console.error('Filter options error:', err);
      }
    },
    async fetchReport() {
      this.loading = true; this.error = null;
      try {
        const payload = {
          company_id: this.filters.company_id,
          analytic_account_ids: Array.isArray(this.filters.analytic_account_ids) ? this.filters.analytic_account_ids : [this.filters.analytic_account_ids],
          date_from: this.filters.date_from,
          date_to: this.filters.date_to
        };
        const res = await axios.post(`${BASE_URL}api/balance_sheet/combined/by_company/analytic`, payload, {
          headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${localStorage.getItem('token')}` }
        });
        if (res.data.status === 'success') {
          this.report = res.data;
          ['assets','liabilities','equity'].forEach(sec => { const arr = this.report[sec]?.groups || []; if (arr.length) this.expanded.groups[sec].add(arr[0].group_id); });
          const inc = this.report.income?.groups || []; if (inc.length) this.expanded.groups.income.add(inc[0].group_id);
          const exp = this.report.expense?.groups || []; if (exp.length) this.expanded.groups.expense.add(exp[0].group_id);
          this.expanded = this._cloneExpanded(this.expanded);
        } else { this.error = 'Gagal mengambil data'; }
      } catch (err) {
        console.error('Fetch analytic report error:', err);
        this.error = err.response?.data?.message || 'Terjadi kesalahan saat mengambil data';
      } finally { this.loading = false; }
    },
    onCompanyChange() {
      this.fetchFilterOptions();
    },
    _cloneExpanded(exp) {
      return {
        groups: { assets: new Set(exp.groups.assets), liabilities: new Set(exp.groups.liabilities), equity: new Set(exp.groups.equity), income: new Set(exp.groups.income), expense: new Set(exp.groups.expense) },
        accounts: { assets: new Map(exp.accounts.assets), liabilities: new Map(exp.accounts.liabilities), equity: new Map(exp.accounts.equity), income: new Map(exp.accounts.income), expense: new Map(exp.accounts.expense) },
        transactions: new Map(exp.transactions)
      };
    },
    toggleGroup(section, groupId) { const set = this.expanded.groups[section]; if (set.has(groupId)) set.delete(groupId); else set.add(groupId); this.expanded = this._cloneExpanded(this.expanded); },
    isGroupExpanded(section, groupId) { return this.expanded.groups[section]?.has(groupId); },
    toggleAccount(section, groupId, accountId) { if (!this.expanded.accounts[section].has(groupId)) this.expanded.accounts[section].set(groupId, new Set()); const set = this.expanded.accounts[section].get(groupId); if (set.has(accountId)) set.delete(accountId); else set.add(accountId); this.expanded = this._cloneExpanded(this.expanded); },
    isAccountExpanded(section, groupId, accountId) { return this.expanded.accounts[section]?.get(groupId)?.has(accountId) || false; },
    toggleTransactions(section, groupId, accountId, type) { const key = `${section}_${groupId}_${accountId}_${type}`; const curr = this.expanded.transactions.get(key) || false; this.expanded.transactions.set(key, !curr); this.expanded = this._cloneExpanded(this.expanded); },
    isTransactionsExpanded(section, groupId, accountId, type) { return this.expanded.transactions.get(`${section}_${groupId}_${accountId}_${type}`) || false; },
    formatCurrency(amount) { const absAmount = Math.abs(amount || 0); const formatted = new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0, maximumFractionDigits: 0 }).format(absAmount); return (amount || 0) < 0 ? `(${formatted})` : formatted; },
    formatDate(dateString) { const opt = { year: 'numeric', month: 'short', day: 'numeric' }; return new Date(dateString).toLocaleDateString('id-ID', opt); },
    printReport() { window.print(); },
    resetFilters() {
      const now = new Date(); const currentYear = now.getFullYear();
      this.filters = { company_id: 1, analytic_account_ids: [], date_from: `${currentYear}-01-01`, date_to: `${currentYear}-12-31` };
      this.report = null; this.error = null;
      this.fetchFilterOptions();
    }
  },
  computed: {
    assetsEnd() { return this.report?.assets?.grand_total?.ending_balance ?? 0; },
    liabilitiesEnd() { return this.report?.liabilities?.grand_total?.ending_balance ?? 0; },
    equityEnd() { return this.report?.equity?.grand_total?.ending_balance ?? 0; },
    pnlNet() {
      // Prefer profit_loss.net_profit from endpoint; ensure sign (loss negative)
      const net = this.report?.profit_loss?.net_profit ?? 0;
      const isProfit = this.report?.profit_loss?.is_profit;
      if (isProfit === false && net > 0) return -net;
      return net;
    },
    rightSide() { return (this.liabilitiesEnd || 0) + (this.equityEnd || 0) + (this.pnlNet || 0); },
    difference() { return (this.assetsEnd || 0) - (this.rightSide || 0); },
    isBalanced() { const tol = 1; return Math.abs(this.difference) <= tol; }
  }
};
</script>

<style scoped>
@media print {
  .bg-gray-50 { background-color: white !important; }
  button { display: none !important; }
  .shadow-md { box-shadow: none !important; }
}
</style>
