<template>
  <div class="p-6 bg-gray-50 min-h-screen">
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">Laporan Balance Sheet (Multi Company)</h1>
      <p class="text-gray-600 mt-2">Struktur: Asset, Liability, Equity, Income, Expense - Gabungan Multi Perusahaan</p>
    </div>

    <!-- Filter Form -->
    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
      <h2 class="text-xl font-semibold text-gray-800 mb-4">Filter Laporan</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Perusahaan</label>
          <select multiple v-model="filters.company_ids" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent min-h-[120px]">
            <option v-for="c in companies" :key="c.id" :value="c.id">{{ c.name }}</option>
          </select>
          <small class="text-gray-500">(Bisa pilih lebih dari satu perusahaan)</small>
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
        <button @click="fetchReport" :disabled="loading || !filters.company_ids.length || !filters.date_from || !filters.date_to" class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:bg-gray-400 disabled:cursor-not-allowed transition-colors">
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
          <h2 class="text-2xl font-bold text-gray-900 uppercase">LAPORAN POSISI KEUANGAN (NERACA) - MULTI COMPANY</h2>
          <p class="text-gray-600 mt-2">Periode: {{ formatDate(report.filters.date_from) }} s/d {{ formatDate(report.filters.date_to) }}</p>
          <p class="text-sm text-gray-500 mt-1">Total Perusahaan: {{ report.total_companies }}</p>
        </div>
      </div>

      <!-- Per Company Reports -->
      <div v-for="(companyData, idx) in report.per_company" :key="companyData.company.id" class="bg-white rounded-lg shadow-md p-6 mb-6">
        <div class="border-b-2 border-gray-300 pb-4 mb-4">
          <h3 class="text-xl font-bold text-gray-900">{{ companyData.company.name }}</h3>
          <p class="text-sm text-gray-500">Company ID: {{ companyData.company.id }}</p>
        </div>

        <!-- Sections for this company -->
        <SectionBlock title="ASSET" color="blue" section="assets" :block="companyData.report.assets" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <SectionBlock title="LIABILITY" color="orange" section="liabilities" :block="companyData.report.liabilities" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <SectionBlock title="EQUITY" color="green" section="equity" :block="companyData.report.equity" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <!-- Income & Expense (P&L) -->
        <div class="bg-white rounded-lg shadow-md overflow-hidden mt-6">
          <div class="bg-purple-900 text-white px-6 py-4">
            <h3 class="text-2xl font-bold uppercase">PROFIT &amp; LOSS</h3>
          </div>
          <div class="divide-y divide-gray-300">
            <div class="bg-purple-100 border-t-2 border-purple-300">
              <div class="px-6 py-3 text-gray-900 font-bold">Pendapatan (Income)</div>
              <div class="px-6 pb-4">
                <template v-for="grp in companyData.report.profit_loss.income.groups" :key="'inc-' + grp.group_id">
                  <GroupBlock :group="grp" section="income" color="purple" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />
                </template>
              </div>
            </div>
            <div class="bg-pink-100 border-t-2 border-pink-300">
              <div class="px-6 py-3 text-gray-900 font-bold">Biaya (Expense)</div>
              <div class="px-6 pb-4">
                <template v-for="grp in companyData.report.profit_loss.expense.groups" :key="'exp-' + grp.group_id">
                  <GroupBlock :group="grp" section="expense" color="pink" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />
                </template>
              </div>
            </div>
          </div>
          <div class="bg-purple-50 px-6 py-4 border-t">
            <div class="flex items-center justify-between">
              <div class="text-gray-800 font-semibold">Net Profit/Loss</div>
              <div :class="getPnlNet(companyData.report) >= 0 ? 'text-green-700' : 'text-red-700'" class="text-xl font-bold">{{ formatCurrency(getPnlNet(companyData.report)) }}</div>
            </div>
          </div>
        </div>

        <!-- Summary per company -->
        <div class="bg-white rounded-lg shadow-md p-6 mt-6">
          <h3 class="text-xl font-bold text-gray-800 mb-4">Ringkasan - {{ companyData.company.name }}</h3>
          <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
            <div class="bg-blue-50 p-4 rounded-lg">
              <p class="text-sm text-gray-600">Aset (Ending)</p>
              <p class="text-2xl font-bold text-blue-700">{{ formatCurrency(getAssetsEnd(companyData.report)) }}</p>
            </div>
            <div class="bg-orange-50 p-4 rounded-lg">
              <p class="text-sm text-gray-600">Liabilitas (Ending)</p>
              <p class="text-2xl font-bold text-orange-700">{{ formatCurrency(getLiabilitiesEnd(companyData.report)) }}</p>
            </div>
            <div class="bg-green-50 p-4 rounded-lg">
              <p class="text-sm text-gray-600">Ekuitas (Ending)</p>
              <p class="text-2xl font-bold text-green-700">{{ formatCurrency(getEquityEnd(companyData.report)) }}</p>
            </div>
            <div :class="[getPnlNet(companyData.report) >= 0 ? 'bg-purple-50' : 'bg-pink-50', 'p-4', 'rounded-lg']">
              <p class="text-sm text-gray-600">Profit/Loss (Net)</p>
              <p :class="['text-2xl', 'font-bold', getPnlNet(companyData.report) >= 0 ? 'text-green-700' : 'text-red-700']">{{ formatCurrency(getPnlNet(companyData.report)) }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Consolidated Report -->
      <div v-if="consolidatedReport" class="bg-gradient-to-r from-indigo-50 to-purple-50 rounded-lg shadow-lg p-8 border-4 border-indigo-300">
        <div class="text-center border-b-4 border-indigo-400 pb-4 mb-6">
          <h2 class="text-3xl font-bold text-indigo-900 uppercase">LAPORAN KONSOLIDASI (AGREGASI)</h2>
          <p class="text-lg text-indigo-700 mt-2">Penjumlahan Semua Perusahaan</p>
          <p class="text-sm text-indigo-600 mt-1">Total {{ report.total_companies }} Perusahaan</p>
        </div>

        <!-- Consolidated Sections -->
        <SectionBlock title="ASSET (CONSOLIDATED)" color="blue" section="assets" :block="consolidatedReport.assets" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <SectionBlock title="LIABILITY (CONSOLIDATED)" color="orange" section="liabilities" :block="consolidatedReport.liabilities" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <SectionBlock title="EQUITY (CONSOLIDATED)" color="green" section="equity" :block="consolidatedReport.equity" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <!-- Consolidated P&L -->
        <div class="bg-white rounded-lg shadow-md overflow-hidden mt-6">
          <div class="bg-purple-900 text-white px-6 py-4">
            <h3 class="text-2xl font-bold uppercase">PROFIT &amp; LOSS (CONSOLIDATED)</h3>
          </div>
          <div class="divide-y divide-gray-300">
            <div class="bg-purple-100 border-t-2 border-purple-300">
              <div class="px-6 py-3 text-gray-900 font-bold">Pendapatan (Income)</div>
              <div class="px-6 pb-4">
                <template v-for="grp in consolidatedReport.income.groups" :key="'cons-inc-' + grp.group_id">
                  <GroupBlock :group="grp" section="income" color="purple" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />
                </template>
              </div>
            </div>
            <div class="bg-pink-100 border-t-2 border-pink-300">
              <div class="px-6 py-3 text-gray-900 font-bold">Biaya (Expense)</div>
              <div class="px-6 pb-4">
                <template v-for="grp in consolidatedReport.expense.groups" :key="'cons-exp-' + grp.group_id">
                  <GroupBlock :group="grp" section="expense" color="pink" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />
                </template>
              </div>
            </div>
          </div>
          <div class="bg-purple-50 px-6 py-4 border-t">
            <div class="flex items-center justify-between">
              <div class="text-gray-800 font-semibold">Net Profit/Loss (Consolidated)</div>
              <div :class="consolidatedPnlNet >= 0 ? 'text-green-700' : 'text-red-700'" class="text-xl font-bold">{{ formatCurrency(consolidatedPnlNet) }}</div>
            </div>
          </div>
        </div>

        <!-- Consolidated Summary -->
        <div class="bg-white rounded-lg shadow-md p-6 mt-6 border-2 border-indigo-300">
          <h3 class="text-xl font-bold text-indigo-900 mb-4">Ringkasan Konsolidasi</h3>
          <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
            <div class="bg-blue-50 p-4 rounded-lg border-2 border-blue-300">
              <p class="text-sm text-gray-600">Total Aset (Ending)</p>
              <p class="text-2xl font-bold text-blue-700">{{ formatCurrency(consolidatedAssetsEnd) }}</p>
            </div>
            <div class="bg-orange-50 p-4 rounded-lg border-2 border-orange-300">
              <p class="text-sm text-gray-600">Total Liabilitas (Ending)</p>
              <p class="text-2xl font-bold text-orange-700">{{ formatCurrency(consolidatedLiabilitiesEnd) }}</p>
            </div>
            <div class="bg-green-50 p-4 rounded-lg border-2 border-green-300">
              <p class="text-sm text-gray-600">Total Ekuitas (Ending)</p>
              <p class="text-2xl font-bold text-green-700">{{ formatCurrency(consolidatedEquityEnd) }}</p>
            </div>
            <div :class="[consolidatedPnlNet >= 0 ? 'bg-purple-50 border-purple-300' : 'bg-pink-50 border-pink-300', 'p-4', 'rounded-lg', 'border-2']">
              <p class="text-sm text-gray-600">Total Profit/Loss (Net)</p>
              <p :class="['text-2xl', 'font-bold', consolidatedPnlNet >= 0 ? 'text-green-700' : 'text-red-700']">{{ formatCurrency(consolidatedPnlNet) }}</p>
            </div>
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
  name: 'LaporanBalanceSheetMultiCompany',
  components: { SectionBlock, GroupBlock },
  data() {
    return {
      filters: { company_ids: [], date_from: '', date_to: '' },
      companies: [],
      report: null,
      loading: false,
      error: null,
      expanded: [], // Array of expanded states per company
      consolidatedReport: null,
      consolidatedExpanded: null
    };
  },
  mounted() {
    const now = new Date();
    const currentYear = now.getFullYear();
    this.filters.date_from = `${currentYear}-01-01`;
    this.filters.date_to = `${currentYear}-12-31`;
    this.fetchCompanies();
  },
  methods: {
    async fetchCompanies() {
      try {
        const res = await axios.get(`${BASE_URL}api/balance_sheet/companies`, {
          headers: { 'Authorization': `Bearer ${localStorage.getItem('token')}` }
        });
        if (res.data.status === 'success') {
          this.companies = res.data.companies || [];
          // Default select first company
          if (this.companies.length) {
            this.filters.company_ids = [this.companies[0].id];
          }
        }
      } catch (err) {
        console.error('Fetch companies error:', err);
      }
    },
    async fetchReport() {
      this.loading = true;
      this.error = null;
      try {
        const payload = {
          company_ids: Array.isArray(this.filters.company_ids) ? this.filters.company_ids : [this.filters.company_ids],
          date_from: this.filters.date_from,
          date_to: this.filters.date_to
        };
        const res = await axios.post(`${BASE_URL}api/balance_sheet/financial/combined_multi_company`, payload, {
          headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${localStorage.getItem('token')}` }
        });
        if (res.data.status === 'success') {
          this.report = res.data;
          // Initialize expanded states for each company
          this.expanded = this.report.per_company.map(() => this._createExpandedState());
          // Auto expand first group for each company
          this.report.per_company.forEach((companyData, idx) => {
            ['assets', 'liabilities', 'equity'].forEach(sec => {
              const arr = companyData.report[sec]?.groups || [];
              if (arr.length) this.expanded[idx].groups[sec].add(arr[0].group_id);
            });
            const inc = companyData.report.profit_loss?.income?.groups || [];
            if (inc.length) this.expanded[idx].groups.income.add(inc[0].group_id);
            const exp = companyData.report.profit_loss?.expense?.groups || [];
            if (exp.length) this.expanded[idx].groups.expense.add(exp[0].group_id);
          });
          this.expanded = [...this.expanded]; // Trigger reactivity
          
          // Generate consolidated report
          this.generateConsolidatedReport();
        } else {
          this.error = 'Gagal mengambil data';
        }
      } catch (err) {
        console.error('Fetch multi company report error:', err);
        this.error = err.response?.data?.message || 'Terjadi kesalahan saat mengambil data';
      } finally {
        this.loading = false;
      }
    },
    _createExpandedState() {
      return {
        groups: { assets: new Set(), liabilities: new Set(), equity: new Set(), income: new Set(), expense: new Set() },
        accounts: { assets: new Map(), liabilities: new Map(), equity: new Map(), income: new Map(), expense: new Map() },
        transactions: new Map()
      };
    },
    toggleGroup(companyIdx, section, groupId) {
      const set = this.expanded[companyIdx].groups[section];
      if (set.has(groupId)) set.delete(groupId);
      else set.add(groupId);
      this.expanded = [...this.expanded]; // Trigger reactivity
    },
    isGroupExpanded(companyIdx, section, groupId) {
      return this.expanded[companyIdx]?.groups[section]?.has(groupId) || false;
    },
    toggleAccount(companyIdx, section, groupId, accountId) {
      if (!this.expanded[companyIdx].accounts[section].has(groupId)) {
        this.expanded[companyIdx].accounts[section].set(groupId, new Set());
      }
      const set = this.expanded[companyIdx].accounts[section].get(groupId);
      if (set.has(accountId)) set.delete(accountId);
      else set.add(accountId);
      this.expanded = [...this.expanded]; // Trigger reactivity
    },
    isAccountExpanded(companyIdx, section, groupId, accountId) {
      return this.expanded[companyIdx]?.accounts[section]?.get(groupId)?.has(accountId) || false;
    },
    toggleTransactions(companyIdx, section, groupId, accountId, type) {
      const key = `${section}_${groupId}_${accountId}_${type}`;
      const curr = this.expanded[companyIdx].transactions.get(key) || false;
      this.expanded[companyIdx].transactions.set(key, !curr);
      this.expanded = [...this.expanded]; // Trigger reactivity
    },
    isTransactionsExpanded(companyIdx, section, groupId, accountId, type) {
      return this.expanded[companyIdx]?.transactions.get(`${section}_${groupId}_${accountId}_${type}`) || false;
    },
    formatCurrency(amount) {
      const absAmount = Math.abs(amount || 0);
      const formatted = new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0, maximumFractionDigits: 0 }).format(absAmount);
      return (amount || 0) < 0 ? `(${formatted})` : formatted;
    },
    formatDate(dateString) {
      const opt = { year: 'numeric', month: 'short', day: 'numeric' };
      return new Date(dateString).toLocaleDateString('id-ID', opt);
    },
    printReport() {
      window.print();
    },
    resetFilters() {
      const now = new Date();
      const currentYear = now.getFullYear();
      this.filters = { company_ids: [], date_from: `${currentYear}-01-01`, date_to: `${currentYear}-12-31` };
      this.report = null;
      this.error = null;
      this.fetchCompanies();
    },
    getAssetsEnd(report) {
      return report?.assets?.grand_total?.ending_balance ?? 0;
    },
    getLiabilitiesEnd(report) {
      return report?.liabilities?.grand_total?.ending_balance ?? 0;
    },
    getEquityEnd(report) {
      return report?.equity?.grand_total?.ending_balance ?? 0;
    },
    getPnlNet(report) {
      const net = report?.profit_loss?.profit_loss?.net_profit ?? 0;
      const isProfit = report?.profit_loss?.profit_loss?.is_profit;
      if (isProfit === false && net > 0) return -net;
      return net;
    },
    getRightSide(report) {
      return (this.getLiabilitiesEnd(report) || 0) + (this.getEquityEnd(report) || 0) + (this.getPnlNet(report) || 0);
    },
    getDifference(report) {
      return (this.getAssetsEnd(report) || 0) - this.getRightSide(report);
    },
    isBalanced(report) {
      const tol = 1;
      return Math.abs(this.getDifference(report)) <= tol;
    },
    generateConsolidatedReport() {
      if (!this.report || !this.report.per_company || !this.report.per_company.length) {
        this.consolidatedReport = null;
        return;
      }

      // Aggregate all groups and accounts from all companies
      const consolidated = {
        assets: this.aggregateSection('assets'),
        liabilities: this.aggregateSection('liabilities'),
        equity: this.aggregateSection('equity'),
        income: this.aggregatePnLSection('income'),
        expense: this.aggregatePnLSection('expense')
      };

      this.consolidatedReport = consolidated;
      this.consolidatedExpanded = this._createExpandedState();
      
      // Auto expand first group
      ['assets', 'liabilities', 'equity'].forEach(sec => {
        const arr = consolidated[sec]?.groups || [];
        if (arr.length) this.consolidatedExpanded.groups[sec].add(arr[0].group_id);
      });
      const inc = consolidated.income?.groups || [];
      if (inc.length) this.consolidatedExpanded.groups.income.add(inc[0].group_id);
      const exp = consolidated.expense?.groups || [];
      if (exp.length) this.consolidatedExpanded.groups.expense.add(exp[0].group_id);
    },
    aggregateSection(sectionName) {
      const groupsMap = new Map(); // Now keyed by group_name
      let grandTotal = { opening_debit: 0, opening_credit: 0, opening_balance: 0, period_debit: 0, period_credit: 0, period_balance: 0, ending_debit: 0, ending_credit: 0, ending_balance: 0 };

      this.report.per_company.forEach(companyData => {
        const section = companyData.report[sectionName];
        if (!section || !section.groups) return;

        section.groups.forEach(group => {
          const groupKey = group.group_name; // Use group_name as key
          
          if (!groupsMap.has(groupKey)) {
            groupsMap.set(groupKey, {
              group_id: group.group_id, // Keep first group_id encountered
              group_name: group.group_name,
              group_code: group.group_code,
              opening_debit: 0, opening_credit: 0, opening_balance: 0,
              period_debit: 0, period_credit: 0, period_balance: 0,
              ending_debit: 0, ending_credit: 0, ending_balance: 0,
              accounts: new Map() // Keyed by account_name
            });
          }
          const consolidatedGroup = groupsMap.get(groupKey);
          consolidatedGroup.opening_debit += group.opening_debit || 0;
          consolidatedGroup.opening_credit += group.opening_credit || 0;
          consolidatedGroup.opening_balance += group.opening_balance || 0;
          consolidatedGroup.period_debit += group.period_debit || 0;
          consolidatedGroup.period_credit += group.period_credit || 0;
          consolidatedGroup.period_balance += group.period_balance || 0;
          consolidatedGroup.ending_debit += group.ending_debit || 0;
          consolidatedGroup.ending_credit += group.ending_credit || 0;
          consolidatedGroup.ending_balance += group.ending_balance || 0;

          // Aggregate accounts by account_name
          group.accounts?.forEach(account => {
            const accountKey = account.account_name;
            
            if (!consolidatedGroup.accounts.has(accountKey)) {
              consolidatedGroup.accounts.set(accountKey, {
                account_id: account.account_id,
                account_code: account.account_code,
                account_name: account.account_name,
                account_type: account.account_type,
                opening_debit: 0, opening_credit: 0, opening_balance: 0,
                period_debit: 0, period_credit: 0, period_balance: 0,
                ending_debit: 0, ending_credit: 0, ending_balance: 0,
                opening_transactions: [],
                period_transactions: [],
                opening_transaction_count: 0,
                period_transaction_count: 0
              });
            }
            const consolidatedAccount = consolidatedGroup.accounts.get(accountKey);
            consolidatedAccount.opening_debit += account.opening_debit || 0;
            consolidatedAccount.opening_credit += account.opening_credit || 0;
            consolidatedAccount.opening_balance += account.opening_balance || 0;
            consolidatedAccount.period_debit += account.period_debit || 0;
            consolidatedAccount.period_credit += account.period_credit || 0;
            consolidatedAccount.period_balance += account.period_balance || 0;
            consolidatedAccount.ending_debit += account.ending_debit || 0;
            consolidatedAccount.ending_credit += account.ending_credit || 0;
            consolidatedAccount.ending_balance += account.ending_balance || 0;
            consolidatedAccount.opening_transactions.push(...(account.opening_transactions || []));
            consolidatedAccount.period_transactions.push(...(account.period_transactions || []));
            consolidatedAccount.opening_transaction_count += account.opening_transaction_count || 0;
            consolidatedAccount.period_transaction_count += account.period_transaction_count || 0;
          });
        });

        // Add to grand total
        if (section.grand_total) {
          grandTotal.opening_debit += section.grand_total.opening_debit || 0;
          grandTotal.opening_credit += section.grand_total.opening_credit || 0;
          grandTotal.opening_balance += section.grand_total.opening_balance || 0;
          grandTotal.period_debit += section.grand_total.period_debit || 0;
          grandTotal.period_credit += section.grand_total.period_credit || 0;
          grandTotal.period_balance += section.grand_total.period_balance || 0;
          grandTotal.ending_debit += section.grand_total.ending_debit || 0;
          grandTotal.ending_credit += section.grand_total.ending_credit || 0;
          grandTotal.ending_balance += section.grand_total.ending_balance || 0;
        }
      });

      // Convert maps to arrays
      const groups = Array.from(groupsMap.values()).map(group => ({
        ...group,
        accounts: Array.from(group.accounts.values())
      }));

      return { groups, grand_total: grandTotal };
    },
    aggregatePnLSection(sectionName) {
      const groupsMap = new Map(); // Now keyed by group_name

      this.report.per_company.forEach(companyData => {
        const pnl = companyData.report.profit_loss;
        if (!pnl || !pnl[sectionName] || !pnl[sectionName].groups) return;

        pnl[sectionName].groups.forEach(group => {
          const groupKey = group.group_name; // Use group_name as key
          
          if (!groupsMap.has(groupKey)) {
            groupsMap.set(groupKey, {
              group_id: group.group_id,
              group_name: group.group_name,
              group_code: group.group_code,
              opening_debit: 0, opening_credit: 0, opening_balance: 0,
              period_debit: 0, period_credit: 0, period_balance: 0,
              ending_debit: 0, ending_credit: 0, ending_balance: 0,
              accounts: new Map() // Keyed by account_name
            });
          }
          const consolidatedGroup = groupsMap.get(groupKey);
          consolidatedGroup.opening_debit += group.opening_debit || 0;
          consolidatedGroup.opening_credit += group.opening_credit || 0;
          consolidatedGroup.opening_balance += group.opening_balance || 0;
          consolidatedGroup.period_debit += group.period_debit || 0;
          consolidatedGroup.period_credit += group.period_credit || 0;
          consolidatedGroup.period_balance += group.period_balance || 0;
          consolidatedGroup.ending_debit += group.ending_debit || 0;
          consolidatedGroup.ending_credit += group.ending_credit || 0;
          consolidatedGroup.ending_balance += group.ending_balance || 0;

          // Aggregate accounts by account_name
          group.accounts?.forEach(account => {
            const accountKey = account.account_name;
            
            if (!consolidatedGroup.accounts.has(accountKey)) {
              consolidatedGroup.accounts.set(accountKey, {
                account_id: account.account_id,
                account_code: account.account_code,
                account_name: account.account_name,
                account_type: account.account_type,
                opening_debit: 0, opening_credit: 0, opening_balance: 0,
                period_debit: 0, period_credit: 0, period_balance: 0,
                ending_debit: 0, ending_credit: 0, ending_balance: 0,
                opening_transactions: [],
                period_transactions: [],
                opening_transaction_count: 0,
                period_transaction_count: 0
              });
            }
            const consolidatedAccount = consolidatedGroup.accounts.get(accountKey);
            consolidatedAccount.opening_debit += account.opening_debit || 0;
            consolidatedAccount.opening_credit += account.opening_credit || 0;
            consolidatedAccount.opening_balance += account.opening_balance || 0;
            consolidatedAccount.period_debit += account.period_debit || 0;
            consolidatedAccount.period_credit += account.period_credit || 0;
            consolidatedAccount.period_balance += account.period_balance || 0;
            consolidatedAccount.ending_debit += account.ending_debit || 0;
            consolidatedAccount.ending_credit += account.ending_credit || 0;
            consolidatedAccount.ending_balance += account.ending_balance || 0;
            consolidatedAccount.opening_transactions.push(...(account.opening_transactions || []));
            consolidatedAccount.period_transactions.push(...(account.period_transactions || []));
            consolidatedAccount.opening_transaction_count += account.opening_transaction_count || 0;
            consolidatedAccount.period_transaction_count += account.period_transaction_count || 0;
          });
        });
      });

      const groups = Array.from(groupsMap.values()).map(group => ({
        ...group,
        accounts: Array.from(group.accounts.values())
      }));

      return { groups };
    },
    toggleConsolidatedGroup(section, groupId) {
      const set = this.consolidatedExpanded.groups[section];
      if (set.has(groupId)) set.delete(groupId);
      else set.add(groupId);
      this.consolidatedExpanded = this._cloneExpanded(this.consolidatedExpanded);
    },
    isConsolidatedGroupExpanded(section, groupId) {
      return this.consolidatedExpanded?.groups[section]?.has(groupId) || false;
    },
    toggleConsolidatedAccount(section, groupId, accountId) {
      if (!this.consolidatedExpanded.accounts[section].has(groupId)) {
        this.consolidatedExpanded.accounts[section].set(groupId, new Set());
      }
      const set = this.consolidatedExpanded.accounts[section].get(groupId);
      if (set.has(accountId)) set.delete(accountId);
      else set.add(accountId);
      this.consolidatedExpanded = this._cloneExpanded(this.consolidatedExpanded);
    },
    isConsolidatedAccountExpanded(section, groupId, accountId) {
      return this.consolidatedExpanded?.accounts[section]?.get(groupId)?.has(accountId) || false;
    },
    toggleConsolidatedTransactions(section, groupId, accountId, type) {
      const key = `${section}_${groupId}_${accountId}_${type}`;
      const curr = this.consolidatedExpanded.transactions.get(key) || false;
      this.consolidatedExpanded.transactions.set(key, !curr);
      this.consolidatedExpanded = this._cloneExpanded(this.consolidatedExpanded);
    },
    isConsolidatedTransactionsExpanded(section, groupId, accountId, type) {
      return this.consolidatedExpanded?.transactions.get(`${section}_${groupId}_${accountId}_${type}`) || false;
    }
  },
  computed: {
    consolidatedAssetsEnd() {
      return this.consolidatedReport?.assets?.grand_total?.ending_balance ?? 0;
    },
    consolidatedLiabilitiesEnd() {
      return this.consolidatedReport?.liabilities?.grand_total?.ending_balance ?? 0;
    },
    consolidatedEquityEnd() {
      return this.consolidatedReport?.equity?.grand_total?.ending_balance ?? 0;
    },
    consolidatedPnlNet() {
      let incomeTotal = 0;
      let expenseTotal = 0;
      
      this.consolidatedReport?.income?.groups?.forEach(group => {
        incomeTotal += group.ending_balance || 0;
      });
      
      this.consolidatedReport?.expense?.groups?.forEach(group => {
        expenseTotal += group.ending_balance || 0;
      });
      
      // Income negative, expense positive, so net = income + expense
      return incomeTotal + expenseTotal;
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
