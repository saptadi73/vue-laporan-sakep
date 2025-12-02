<template>
  <div class="p-6 bg-gray-50 min-h-screen">
    <!-- Header -->
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">Laporan Balance Sheet (Lengkap)</h1>
      <p class="text-gray-600 mt-2">Struktur formal: Asset, Liability, Profit & Loss, Equity</p>
    </div>

    <!-- Filter Form -->
    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
      <h2 class="text-xl font-semibold text-gray-800 mb-4">Filter Laporan</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <!-- Dropdown Perusahaan -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Nama Perusahaan</label>
          <select v-model="filters.company_id" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent">
            <option value="" disabled>Pilih Perusahaan</option>
            <option value="1">Induk</option>
            <option value="2">Perusahaan 1</option>
            <option value="3">Perusahaan 2</option>
            <option value="4">Perusahaan 3</option>
          </select>
        </div>
        <!-- Tanggal Awal -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Tanggal Awal Periode</label>
          <input v-model="filters.date_from" type="date" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" />
        </div>
        <!-- Tanggal Akhir -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Tanggal Akhir Periode</label>
          <input v-model="filters.date_to" type="date" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" />
        </div>
      </div>
      <div class="mt-4 flex gap-3">
        <button @click="fetchReport" :disabled="loading || !filters.company_id || !filters.date_from || !filters.date_to" class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:bg-gray-400 disabled:cursor-not-allowed transition-colors">
          <span v-if="loading">Loading...</span>
          <span v-else>Tampilkan Laporan</span>
        </button>
        <button @click="resetFilters" class="px-6 py-2 bg-gray-500 text-white rounded-lg hover:bg-gray-600 transition-colors">Reset</button>
      </div>
    </div>

    <!-- Loading -->
    <div v-if="loading" class="flex justify-center items-center py-12">
      <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
    </div>

    <!-- Error -->
    <div v-if="error" class="bg-red-50 border border-red-200 rounded-lg p-4 mb-6">
      <p class="text-red-800">{{ error }}</p>
    </div>

    <!-- Report Content -->
    <div v-if="report && !loading" class="space-y-6">
      <!-- Company Header -->
      <div class="bg-white rounded-lg shadow-md p-8">
        <div class="text-center border-b-2 border-gray-300 pb-4 mb-4">
          <h2 class="text-2xl font-bold text-gray-900 uppercase">{{ report.company.name }}</h2>
          <h3 class="text-xl font-semibold text-gray-700 mt-2">LAPORAN POSISI KEUANGAN (NERACA) - LENGKAP</h3>
          <p class="text-gray-600 mt-2">Periode: {{ formatDate(report.filters.date_from) }} s/d {{ formatDate(report.filters.date_to) }}</p>
          <p class="text-sm text-gray-500 mt-1">Mata Uang: {{ report.company.currency }}</p>
        </div>
      </div>

      <!-- ASSETS -->
      <SectionBlock title="ASSET" color="blue" :section="'assets'" :block="report.assets" :expanded="expanded" @toggle-group="toggleGroup" @toggle-account="toggleAccount" @toggle-transactions="toggleTransactions" :is-group-expanded="isGroupExpanded" :is-account-expanded="isAccountExpanded" :is-transactions-expanded="isTransactionsExpanded" :format-currency="formatCurrency" :format-date="formatDate" />

      <!-- LIABILITIES -->
      <SectionBlock title="LIABILITY" color="orange" :section="'liabilities'" :block="report.liabilities" :expanded="expanded" @toggle-group="toggleGroup" @toggle-account="toggleAccount" @toggle-transactions="toggleTransactions" :is-group-expanded="isGroupExpanded" :is-account-expanded="isAccountExpanded" :is-transactions-expanded="isTransactionsExpanded" :format-currency="formatCurrency" :format-date="formatDate" />

      <!-- EQUITY -->
      <SectionBlock title="EQUITY" color="green" :section="'equity'" :block="report.equity" :expanded="expanded" @toggle-group="toggleGroup" @toggle-account="toggleAccount" @toggle-transactions="toggleTransactions" :is-group-expanded="isGroupExpanded" :is-account-expanded="isAccountExpanded" :is-transactions-expanded="isTransactionsExpanded" :format-currency="formatCurrency" :format-date="formatDate" />

      <!-- PROFIT & LOSS -->
      <div class="bg-white rounded-lg shadow-md overflow-hidden">
        <div class="bg-purple-900 text-white px-6 py-4">
          <h3 class="text-2xl font-bold uppercase">PROFIT &amp; LOSS</h3>
        </div>

        <!-- Income -->
        <div class="divide-y divide-gray-300">
          <div class="bg-purple-100 border-t-2 border-purple-300">
            <div class="px-6 py-3 text-gray-900 font-bold">Pendapatan (Income)</div>
            <div class="px-6 pb-4">
              <template v-for="grp in report.profit_loss.income.groups" :key="'inc-' + grp.group_id">
                <GroupBlock
                  :group="grp"
                  section="income"
                  color="purple"
                  :expanded="expanded"
                  @toggle-group="toggleGroup"
                  @toggle-account="toggleAccount"
                  @toggle-transactions="toggleTransactions"
                  :is-group-expanded="isGroupExpanded"
                  :is-account-expanded="isAccountExpanded"
                  :is-transactions-expanded="isTransactionsExpanded"
                  :format-currency="formatCurrency"
                  :format-date="formatDate"
                />
              </template>
            </div>
          </div>

          <!-- Expense -->
          <div class="bg-pink-100 border-t-2 border-pink-300">
            <div class="px-6 py-3 text-gray-900 font-bold">Biaya (Expense)</div>
            <div class="px-6 pb-4">
              <template v-for="grp in report.profit_loss.expense.groups" :key="'exp-' + grp.group_id">
                <GroupBlock
                  :group="grp"
                  section="expense"
                  color="pink"
                  :expanded="expanded"
                  @toggle-group="toggleGroup"
                  @toggle-account="toggleAccount"
                  @toggle-transactions="toggleTransactions"
                  :is-group-expanded="isGroupExpanded"
                  :is-account-expanded="isAccountExpanded"
                  :is-transactions-expanded="isTransactionsExpanded"
                  :format-currency="formatCurrency"
                  :format-date="formatDate"
                />
              </template>
            </div>
          </div>
        </div>

        <!-- Net Profit/Loss Summary -->
        <div class="bg-purple-50 px-6 py-4 border-t">
          <div class="flex items-center justify-between">
            <div class="text-gray-800 font-semibold">Net Profit/Loss</div>
            <div :class="report.profit_loss.profit_loss.is_profit ? 'text-green-700' : 'text-red-700'" class="text-xl font-bold">
              {{ formatCurrency(report.profit_loss.profit_loss.net_profit) }}
            </div>
          </div>
        </div>
      </div>

      <!-- Overall Summary -->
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
            <p class="font-semibold" :class="isBalanced ? 'text-green-800' : 'text-red-800'">
              Status: {{ isBalanced ? 'Balanced ✓' : 'Not Balanced ✗' }}
            </p>
            <p v-if="!isBalanced" class="text-red-800">
              Difference: {{ formatCurrency(difference) }}
            </p>
          </div>
        </div>
      </div>

      <!-- Actions -->
      <div class="flex gap-3 justify-end">
        <button @click="printReport" class="px-6 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors">Print Laporan</button>
        <button @click="exportToExcel" class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors">Export to Excel</button>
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
  name: 'LaporanBalanceSheetFull',
  components: { SectionBlock, GroupBlock },
  data() {
    return {
      filters: { company_id: '', date_from: '', date_to: '' },
      report: null,
      loading: false,
      error: null,
      expanded: {
        groups: {
          assets: new Set(),
          liabilities: new Set(),
          equity: new Set(),
          income: new Set(),
          expense: new Set()
        },
        accounts: {
          assets: new Map(),
          liabilities: new Map(),
          equity: new Map(),
          income: new Map(),
          expense: new Map()
        },
        transactions: new Map() // key: `${section}_${groupId}_${accountId}_${type}`
      }
    };
  },
  mounted() {
    const now = new Date();
    const currentYear = now.getFullYear();
    this.filters.date_from = `${currentYear}-01-01`;
    this.filters.date_to = `${currentYear}-12-31`;
  },
  methods: {
    async fetchReport() {
      this.loading = true; this.error = null;
      try {
        const payload = { company_id: parseInt(this.filters.company_id), date_from: this.filters.date_from, date_to: this.filters.date_to };
        const response = await axios.post(`${BASE_URL}api/balance_sheet/export/bs_report`, payload, {
          headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${localStorage.getItem('token')}` }
        });
        if (response.data.status === 'success') {
          this.report = response.data;
          // Auto-expand first group of each section if exists
          ['assets','liabilities','equity'].forEach(sec => { const arr = this.report[sec]?.groups || []; if (arr.length) this.expanded.groups[sec].add(arr[0].group_id); });
          const inc = this.report.profit_loss?.income?.groups || []; if (inc.length) this.expanded.groups.income.add(inc[0].group_id);
          const exp = this.report.profit_loss?.expense?.groups || []; if (exp.length) this.expanded.groups.expense.add(exp[0].group_id);
          // force reactivity for Sets/Maps containers
          this.expanded = this._cloneExpanded(this.expanded);
        } else {
          this.error = 'Gagal mengambil data balance sheet';
        }
      } catch (err) {
        console.error('Error fetching report:', err);
        this.error = err.response?.data?.message || 'Terjadi kesalahan saat mengambil data';
      } finally { this.loading = false; }
    },
    _cloneExpanded(exp) {
      return {
        groups: {
          assets: new Set(exp.groups.assets),
          liabilities: new Set(exp.groups.liabilities),
          equity: new Set(exp.groups.equity),
          income: new Set(exp.groups.income),
          expense: new Set(exp.groups.expense)
        },
        accounts: {
          assets: new Map(exp.accounts.assets),
          liabilities: new Map(exp.accounts.liabilities),
          equity: new Map(exp.accounts.equity),
          income: new Map(exp.accounts.income),
          expense: new Map(exp.accounts.expense)
        },
        transactions: new Map(exp.transactions)
      };
    },
    toggleGroup(section, groupId) {
      const set = this.expanded.groups[section];
      if (set.has(groupId)) set.delete(groupId); else set.add(groupId);
      this.expanded = this._cloneExpanded(this.expanded);
    },
    isGroupExpanded(section, groupId) { return this.expanded.groups[section]?.has(groupId); },
    toggleAccount(section, groupId, accountId) {
      if (!this.expanded.accounts[section].has(groupId)) this.expanded.accounts[section].set(groupId, new Set());
      const set = this.expanded.accounts[section].get(groupId);
      if (set.has(accountId)) set.delete(accountId); else set.add(accountId);
      this.expanded = this._cloneExpanded(this.expanded);
    },
    isAccountExpanded(section, groupId, accountId) { return this.expanded.accounts[section]?.get(groupId)?.has(accountId) || false; },
    toggleTransactions(section, groupId, accountId, type) {
      const key = `${section}_${groupId}_${accountId}_${type}`;
      const curr = this.expanded.transactions.get(key) || false;
      this.expanded.transactions.set(key, !curr);
      this.expanded = this._cloneExpanded(this.expanded);
    },
    isTransactionsExpanded(section, groupId, accountId, type) { return this.expanded.transactions.get(`${section}_${groupId}_${accountId}_${type}`) || false; },
    resetFilters() {
      const now = new Date(); const currentYear = now.getFullYear();
      this.filters.company_id = ''; this.filters.date_from = `${currentYear}-01-01`; this.filters.date_to = `${currentYear}-12-31`;
      this.report = null; this.error = null;
      this.expanded = this._cloneExpanded({ groups: { assets:new Set(), liabilities:new Set(), equity:new Set(), income:new Set(), expense:new Set() }, accounts: { assets:new Map(), liabilities:new Map(), equity:new Map(), income:new Map(), expense:new Map() }, transactions: new Map() });
    },
    formatCurrency(amount) {
      const absAmount = Math.abs(amount || 0);
      const formatted = new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0, maximumFractionDigits: 0 }).format(absAmount);
      return (amount || 0) < 0 ? `(${formatted})` : formatted;
    },
    formatDate(dateString) { const opt = { year: 'numeric', month: 'short', day: 'numeric' }; return new Date(dateString).toLocaleDateString('id-ID', opt); },
    printReport() { window.print(); },
    exportToExcel() { alert('Fitur export to Excel akan segera ditambahkan'); }
  },
  computed: {
    assetsEnd() {
      return this.report?.totals?.assets?.ending_balance ?? 0;
    },
    liabilitiesEnd() {
      return this.report?.totals?.liabilities?.ending_balance ?? 0;
    },
    equityEnd() {
      return this.report?.totals?.equity?.ending_balance ?? 0;
    },
    pnlNet() {
      // Always return negative for loss, positive for profit
      const net = this.report?.profit_loss?.profit_loss?.net_profit ?? 0;
      // If API gives loss as positive, invert sign if is_profit is false
      if (this.report?.profit_loss?.profit_loss && this.report.profit_loss.profit_loss.is_profit === false && net > 0) {
        return net;
      }
      return -net;
    },
    rightSide() {
      // Liabilities + Equity + PnL (negative if loss)
      return (this.liabilitiesEnd || 0) + (this.equityEnd || 0) + (this.pnlNet || 0);
    },
    difference() {
      return (this.assetsEnd || 0) + (this.rightSide || 0);
    },
    isBalanced() {
      const tol = 1; // tolerance for rounding differences
      return Math.abs(this.difference) <= tol;
    }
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
