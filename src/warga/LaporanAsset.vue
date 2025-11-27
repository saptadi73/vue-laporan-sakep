<template>
  <div class="p-6 bg-gray-50 min-h-screen w-[75vw]">
    <!-- Header -->
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">Laporan Asset</h1>
      <p class="text-gray-600 mt-2">Laporan detail pergerakan asset perusahaan</p>
    </div>

    <!-- Filter Form -->
    <div class="bg-white rounded-lg shadow-md p-6 mb-6">
      <h2 class="text-xl font-semibold text-gray-800 mb-4">Filter Laporan</h2>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <!-- Dropdown Perusahaan -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Nama Perusahaan
          </label>
          <select
            v-model="filters.company_id"
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
          >
            <option value="" disabled>Pilih Perusahaan</option>
            <option value="1">Induk</option>
            <option value="2">Perusahaan 1</option>
            <option value="3">Perusahaan 2</option>
            <option value="4">Perusahaan 3</option>
          </select>
        </div>

        <!-- Tanggal Awal -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Tanggal Awal Periode
          </label>
          <input
            v-model="filters.date_from"
            type="date"
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
          />
        </div>

        <!-- Tanggal Akhir -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">
            Tanggal Akhir Periode
          </label>
          <input
            v-model="filters.date_to"
            type="date"
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent"
          />
        </div>
      </div>

      <!-- Button -->
      <div class="mt-4 flex gap-3">
        <button
          @click="fetchAssetReport"
          :disabled="loading || !filters.company_id || !filters.date_from || !filters.date_to"
          class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 disabled:bg-gray-400 disabled:cursor-not-allowed transition-colors"
        >
          <span v-if="loading">Loading...</span>
          <span v-else>Tampilkan Laporan</span>
        </button>
        <button
          @click="resetFilters"
          class="px-6 py-2 bg-gray-500 text-white rounded-lg hover:bg-gray-600 transition-colors"
        >
          Reset
        </button>
      </div>
    </div>

    <!-- Loading State -->
    <div v-if="loading" class="flex justify-center items-center py-12">
      <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
    </div>

    <!-- Error Message -->
    <div v-if="error" class="bg-red-50 border border-red-200 rounded-lg p-4 mb-6">
      <p class="text-red-800">{{ error }}</p>
    </div>

    <!-- Asset Report -->
    <div v-if="assetReport && !loading" class="space-y-6">
      <!-- Company Info & Report Header -->
      <div class="bg-white rounded-lg shadow-md p-8">
        <div class="text-center border-b-2 border-gray-300 pb-4 mb-4">
          <h2 class="text-2xl font-bold text-gray-900 uppercase">{{ assetReport.company.name }}</h2>
          <h3 class="text-xl font-semibold text-gray-700 mt-2">LAPORAN ASSET</h3>
          <p class="text-gray-600 mt-2">
            Periode: {{ formatDate(assetReport.filters.date_from) }} s/d {{ formatDate(assetReport.filters.date_to) }}
          </p>
          <p class="text-sm text-gray-500 mt-1">Mata Uang: {{ assetReport.company.currency }}</p>
        </div>
      </div>

      <!-- Asset Groups Report -->
      <div class="bg-white rounded-lg shadow-md overflow-hidden">
        <!-- Main ASSET Header -->
        <div class="bg-blue-900 text-white px-6 py-4">
          <h3 class="text-2xl font-bold uppercase">ASSET</h3>
        </div>

        <!-- Groups List -->
        <div class="divide-y divide-gray-300">
          <template v-for="(group, groupIndex) in assetReport.groups" :key="group.group_id">
            <!-- Group Header (Parent) -->
            <div class="bg-blue-100 border-t-2 border-blue-300">
              <div 
                @click="toggleGroup(group.group_id)"
                class="px-6 py-4 cursor-pointer hover:bg-blue-200 transition-colors flex items-center justify-between"
              >
                <div class="flex items-center space-x-3">
                  <button class="text-blue-900 font-bold text-lg">
                    <span v-if="isGroupExpanded(group.group_id)">▼</span>
                    <span v-else>▶</span>
                  </button>
                  <div>
                    <h4 class="text-lg font-bold text-gray-900">{{ group.group_name }}</h4>
                    <p class="text-sm text-gray-600">Kode: {{ group.group_code }}</p>
                  </div>
                </div>
                <div class="text-right">
                  <p class="text-sm text-gray-600">Ending Balance</p>
                  <p class="text-lg font-bold text-gray-900">{{ formatCurrency(group.ending_balance) }}</p>
                </div>
              </div>

              <!-- Group Summary Table (when expanded) -->
              <div v-show="isGroupExpanded(group.group_id)" class="px-6 pb-4">
                <div class="bg-white rounded-lg border border-gray-300 overflow-hidden">
                  <table class="min-w-full text-sm">
                    <thead class="bg-gray-100 border-b border-gray-300">
                      <tr>
                        <th class="px-4 py-2 text-left font-semibold text-gray-700">Keterangan</th>
                        <th class="px-4 py-2 text-right font-semibold text-gray-700">Debit</th>
                        <th class="px-4 py-2 text-right font-semibold text-gray-700">Credit</th>
                        <th class="px-4 py-2 text-right font-semibold text-gray-700">Balance</th>
                      </tr>
                    </thead>
                    <tbody class="divide-y divide-gray-200">
                      <tr class="bg-gray-50">
                        <td class="px-4 py-2 font-medium text-gray-700">Opening Balance</td>
                        <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(group.opening_debit) }}</td>
                        <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(group.opening_credit) }}</td>
                        <td class="px-4 py-2 text-right font-semibold text-gray-900">{{ formatCurrency(group.opening_balance) }}</td>
                      </tr>
                      <tr>
                        <td class="px-4 py-2 font-medium text-gray-700">Period Movement</td>
                        <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(group.period_debit) }}</td>
                        <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(group.period_credit) }}</td>
                        <td class="px-4 py-2 text-right font-semibold text-gray-900">{{ formatCurrency(group.period_balance) }}</td>
                      </tr>
                      <tr class="bg-blue-50 font-bold">
                        <td class="px-4 py-2 text-gray-900">Ending Balance</td>
                        <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(group.ending_debit) }}</td>
                        <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(group.ending_credit) }}</td>
                        <td class="px-4 py-2 text-right text-blue-900">{{ formatCurrency(group.ending_balance) }}</td>
                      </tr>
                    </tbody>
                  </table>
                </div>

                <!-- Accounts within Group -->
                <div class="mt-4 space-y-3">
                  <template v-for="account in group.accounts" :key="account.account_id">
                    <!-- Account Row -->
                    <div class="bg-gray-50 border border-gray-300 rounded-lg overflow-hidden">
                      <div 
                        @click="toggleAccount(group.group_id, account.account_id)"
                        class="px-5 py-3 cursor-pointer hover:bg-gray-100 transition-colors flex items-center justify-between"
                      >
                        <div class="flex items-center space-x-2">
                          <button class="text-gray-700 font-semibold">
                            <span v-if="isAccountExpanded(group.group_id, account.account_id)">▼</span>
                            <span v-else>▶</span>
                          </button>
                          <div>
                            <p class="font-semibold text-gray-900">{{ account.account_code }} - {{ account.account_name }}</p>
                            <p class="text-xs text-gray-500">{{ account.account_type }}</p>
                          </div>
                        </div>
                        <div class="text-right">
                          <p class="text-xs text-gray-600">Ending Balance</p>
                          <p class="font-bold text-gray-900">{{ formatCurrency(account.ending_balance) }}</p>
                        </div>
                      </div>

                      <!-- Account Detail (when expanded) -->
                      <div v-show="isAccountExpanded(group.group_id, account.account_id)" class="px-5 pb-3 bg-white">
                        <!-- Account Summary -->
                        <div class="mb-3">
                          <table class="w-full text-xs border border-gray-300">
                            <thead class="bg-gray-100">
                              <tr>
                                <th class="px-3 py-2 text-left font-semibold text-gray-700">Keterangan</th>
                                <th class="px-3 py-2 text-right font-semibold text-gray-700">Debit</th>
                                <th class="px-3 py-2 text-right font-semibold text-gray-700">Credit</th>
                                <th class="px-3 py-2 text-right font-semibold text-gray-700">Balance</th>
                              </tr>
                            </thead>
                            <tbody class="divide-y divide-gray-200">
                              <tr>
                                <td class="px-3 py-1 text-gray-700">Opening Balance</td>
                                <td class="px-3 py-1 text-right text-gray-900">{{ formatCurrency(account.opening_debit) }}</td>
                                <td class="px-3 py-1 text-right text-gray-900">{{ formatCurrency(account.opening_credit) }}</td>
                                <td class="px-3 py-1 text-right font-semibold text-gray-900">{{ formatCurrency(account.opening_balance) }}</td>
                              </tr>
                              <tr>
                                <td class="px-3 py-1 text-gray-700">Period Movement</td>
                                <td class="px-3 py-1 text-right text-gray-900">{{ formatCurrency(account.period_debit) }}</td>
                                <td class="px-3 py-1 text-right text-gray-900">{{ formatCurrency(account.period_credit) }}</td>
                                <td class="px-3 py-1 text-right font-semibold text-gray-900">{{ formatCurrency(account.period_balance) }}</td>
                              </tr>
                              <tr class="bg-gray-50 font-semibold">
                                <td class="px-3 py-1 text-gray-900">Ending Balance</td>
                                <td class="px-3 py-1 text-right text-gray-900">{{ formatCurrency(account.ending_debit) }}</td>
                                <td class="px-3 py-1 text-right text-gray-900">{{ formatCurrency(account.ending_credit) }}</td>
                                <td class="px-3 py-1 text-right text-blue-800">{{ formatCurrency(account.ending_balance) }}</td>
                              </tr>
                            </tbody>
                          </table>
                        </div>

                        <!-- Opening Transactions -->
                        <div v-if="account.opening_transaction_count > 0" class="mb-3">
                          <div 
                            @click="toggleTransactions(group.group_id, account.account_id, 'opening')"
                            class="bg-amber-50 px-3 py-2 border border-amber-200 cursor-pointer hover:bg-amber-100 flex items-center justify-between"
                          >
                            <div class="flex items-center space-x-2">
                              <span class="text-amber-800 font-semibold text-xs">
                                {{ isTransactionsExpanded(group.group_id, account.account_id, 'opening') ? '▼' : '▶' }}
                              </span>
                              <span class="font-semibold text-amber-900 text-sm">Opening Transactions ({{ account.opening_transaction_count }})</span>
                            </div>
                          </div>
                          <div v-show="isTransactionsExpanded(group.group_id, account.account_id, 'opening')" class="border border-amber-200 border-t-0">
                            <table class="w-full text-xs">
                              <thead class="bg-amber-100">
                                <tr>
                                  <th class="px-2 py-1 text-left text-gray-700">Tanggal</th>
                                  <th class="px-2 py-1 text-left text-gray-700">Move</th>
                                  <th class="px-2 py-1 text-left text-gray-700">Label</th>
                                  <th class="px-2 py-1 text-left text-gray-700">Partner</th>
                                  <th class="px-2 py-1 text-right text-gray-700">Debit</th>
                                  <th class="px-2 py-1 text-right text-gray-700">Credit</th>
                                  <th class="px-2 py-1 text-right text-gray-700">Balance</th>
                                </tr>
                              </thead>
                              <tbody class="bg-white divide-y divide-gray-200">
                                <tr v-for="(trx, idx) in account.opening_transactions" :key="'opening-' + idx">
                                  <td class="px-2 py-1 text-gray-900">{{ formatDate(trx.date) }}</td>
                                  <td class="px-2 py-1 text-gray-900">{{ trx.move_name }}</td>
                                  <td class="px-2 py-1 text-gray-700">{{ trx.label }}</td>
                                  <td class="px-2 py-1 text-gray-700">{{ trx.partner || '-' }}</td>
                                  <td class="px-2 py-1 text-right text-gray-900">{{ formatCurrency(trx.debit) }}</td>
                                  <td class="px-2 py-1 text-right text-gray-900">{{ formatCurrency(trx.credit) }}</td>
                                  <td class="px-2 py-1 text-right font-semibold" :class="trx.balance >= 0 ? 'text-green-700' : 'text-red-700'">
                                    {{ formatCurrency(trx.balance) }}
                                  </td>
                                </tr>
                              </tbody>
                            </table>
                          </div>
                        </div>

                        <!-- Period Transactions -->
                        <div v-if="account.period_transaction_count > 0" class="mb-3">
                          <div 
                            @click="toggleTransactions(group.group_id, account.account_id, 'period')"
                            class="bg-green-50 px-3 py-2 border border-green-200 cursor-pointer hover:bg-green-100 flex items-center justify-between"
                          >
                            <div class="flex items-center space-x-2">
                              <span class="text-green-800 font-semibold text-xs">
                                {{ isTransactionsExpanded(group.group_id, account.account_id, 'period') ? '▼' : '▶' }}
                              </span>
                              <span class="font-semibold text-green-900 text-sm">Period Transactions ({{ account.period_transaction_count }})</span>
                            </div>
                          </div>
                          <div v-show="isTransactionsExpanded(group.group_id, account.account_id, 'period')" class="border border-green-200 border-t-0">
                            <table class="w-full text-xs">
                              <thead class="bg-green-100">
                                <tr>
                                  <th class="px-2 py-1 text-left text-gray-700">Tanggal</th>
                                  <th class="px-2 py-1 text-left text-gray-700">Move</th>
                                  <th class="px-2 py-1 text-left text-gray-700">Label</th>
                                  <th class="px-2 py-1 text-left text-gray-700">Partner</th>
                                  <th class="px-2 py-1 text-right text-gray-700">Debit</th>
                                  <th class="px-2 py-1 text-right text-gray-700">Credit</th>
                                  <th class="px-2 py-1 text-right text-gray-700">Balance</th>
                                </tr>
                              </thead>
                              <tbody class="bg-white divide-y divide-gray-200">
                                <tr v-for="(trx, idx) in account.period_transactions" :key="'period-' + idx">
                                  <td class="px-2 py-1 text-gray-900">{{ formatDate(trx.date) }}</td>
                                  <td class="px-2 py-1 text-gray-900">{{ trx.move_name }}</td>
                                  <td class="px-2 py-1 text-gray-700">{{ trx.label }}</td>
                                  <td class="px-2 py-1 text-gray-700">{{ trx.partner || '-' }}</td>
                                  <td class="px-2 py-1 text-right text-gray-900">{{ formatCurrency(trx.debit) }}</td>
                                  <td class="px-2 py-1 text-right text-gray-900">{{ formatCurrency(trx.credit) }}</td>
                                  <td class="px-2 py-1 text-right font-semibold" :class="trx.balance >= 0 ? 'text-green-700' : 'text-red-700'">
                                    {{ formatCurrency(trx.balance) }}
                                  </td>
                                </tr>
                              </tbody>
                            </table>
                          </div>
                        </div>

                        <div v-if="account.opening_transaction_count === 0 && account.period_transaction_count === 0" class="text-center py-2 text-gray-500 text-sm">
                          Tidak ada transaksi untuk akun ini
                        </div>
                      </div>
                    </div>
                  </template>
                </div>
              </div>
            </div>
          </template>
        </div>

        <!-- Grand Total -->
        <div class="bg-blue-800 text-white px-6 py-4">
          <div class="flex justify-between items-center">
            <h4 class="text-xl font-bold uppercase">GRAND TOTAL - ASSET</h4>
            <div class="text-right">
              <p class="text-sm">Ending Balance</p>
              <p class="text-2xl font-bold">{{ formatCurrency(assetReport.grand_total.ending_balance) }}</p>
            </div>
          </div>
        </div>

        <!-- Grand Total Detail Table -->
        <div class="bg-blue-50 px-6 py-4">
          <table class="w-full text-sm">
            <thead class="bg-blue-100 border-b-2 border-blue-300">
              <tr>
                <th class="px-4 py-2 text-left font-bold text-gray-800">Keterangan</th>
                <th class="px-4 py-2 text-right font-bold text-gray-800">Debit</th>
                <th class="px-4 py-2 text-right font-bold text-gray-800">Credit</th>
                <th class="px-4 py-2 text-right font-bold text-gray-800">Balance</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-blue-200">
              <tr class="bg-white">
                <td class="px-4 py-2 font-semibold text-gray-800">Opening Balance</td>
                <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(assetReport.grand_total.opening_debit) }}</td>
                <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(assetReport.grand_total.opening_credit) }}</td>
                <td class="px-4 py-2 text-right font-bold text-gray-900">{{ formatCurrency(assetReport.grand_total.opening_balance) }}</td>
              </tr>
              <tr class="bg-blue-50">
                <td class="px-4 py-2 font-semibold text-gray-800">Period Movement</td>
                <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(assetReport.grand_total.period_debit) }}</td>
                <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(assetReport.grand_total.period_credit) }}</td>
                <td class="px-4 py-2 text-right font-bold text-gray-900">{{ formatCurrency(assetReport.grand_total.period_balance) }}</td>
              </tr>
              <tr class="bg-blue-200 font-bold">
                <td class="px-4 py-2 text-gray-900">ENDING BALANCE</td>
                <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(assetReport.grand_total.ending_debit) }}</td>
                <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(assetReport.grand_total.ending_credit) }}</td>
                <td class="px-4 py-2 text-right text-blue-900 text-lg">{{ formatCurrency(assetReport.grand_total.ending_balance) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Report Info -->
      <div class="bg-white rounded-lg shadow-md p-6">
        <div class="flex justify-between items-center text-sm text-gray-600">
          <div>
            <p>Total Groups: <span class="font-semibold text-gray-900">{{ assetReport.total_groups }}</span></p>
          </div>
          <div class="text-right">
            <p>Dicetak pada: {{ new Date().toLocaleString('id-ID') }}</p>
          </div>
        </div>
      </div>

      <!-- Print/Export Buttons -->
      <div class="flex gap-3 justify-end">
        <button
          @click="printReport"
          class="px-6 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 transition-colors"
        >
          Print Laporan
        </button>
        <button
          @click="exportToExcel"
          class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors"
        >
          Export to Excel
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import axios from 'axios';
import { BASE_URL } from '../base.url.utils';

export default {
  name: 'LaporanAsset',
  data() {
    return {
      filters: {
        company_id: '',
        date_from: '',
        date_to: ''
      },
      assetReport: null,
      loading: false,
      error: null,
      expandedGroups: new Set(),
      expandedAccounts: new Map(), // Map<groupId, Set<accountId>>
      expandedTransactions: new Map() // Map<groupId_accountId_type, boolean>
    };
  },
  mounted() {
    // Set default dates (current year)
    const now = new Date();
    const currentYear = now.getFullYear();
    this.filters.date_from = `${currentYear}-01-01`;
    this.filters.date_to = `${currentYear}-12-31`;
  },
  methods: {
    async fetchAssetReport() {
      this.loading = true;
      this.error = null;

      try {
        const payload = {
          company_id: parseInt(this.filters.company_id),
          date_from: this.filters.date_from,
          date_to: this.filters.date_to
        };

        const response = await axios.post(`${BASE_URL}api/balance_sheet/export/assets_report`, payload, {
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${localStorage.getItem('token')}`
          }
        });

        if (response.data.status === 'success') {
          this.assetReport = response.data;
          // Auto-expand first group for demo
          if (this.assetReport.groups.length > 0) {
            this.expandedGroups.add(this.assetReport.groups[0].group_id);
          }
        } else {
          this.error = 'Gagal mengambil data laporan asset';
        }
      } catch (err) {
        console.error('Error fetching asset report:', err);
        this.error = err.response?.data?.message || 'Terjadi kesalahan saat mengambil data';
      } finally {
        this.loading = false;
      }
    },
    toggleGroup(groupId) {
      if (this.expandedGroups.has(groupId)) {
        this.expandedGroups.delete(groupId);
      } else {
        this.expandedGroups.add(groupId);
      }
      this.expandedGroups = new Set(this.expandedGroups);
    },
    isGroupExpanded(groupId) {
      return this.expandedGroups.has(groupId);
    },
    toggleAccount(groupId, accountId) {
      if (!this.expandedAccounts.has(groupId)) {
        this.expandedAccounts.set(groupId, new Set());
      }
      const accountSet = this.expandedAccounts.get(groupId);
      if (accountSet.has(accountId)) {
        accountSet.delete(accountId);
      } else {
        accountSet.add(accountId);
      }
      this.expandedAccounts = new Map(this.expandedAccounts);
    },
    isAccountExpanded(groupId, accountId) {
      return this.expandedAccounts.get(groupId)?.has(accountId) || false;
    },
    toggleTransactions(groupId, accountId, type) {
      const key = `${groupId}_${accountId}_${type}`;
      const current = this.expandedTransactions.get(key) || false;
      this.expandedTransactions.set(key, !current);
      this.expandedTransactions = new Map(this.expandedTransactions);
    },
    isTransactionsExpanded(groupId, accountId, type) {
      const key = `${groupId}_${accountId}_${type}`;
      return this.expandedTransactions.get(key) || false;
    },
    resetFilters() {
      const now = new Date();
      const currentYear = now.getFullYear();
      this.filters.company_id = '';
      this.filters.date_from = `${currentYear}-01-01`;
      this.filters.date_to = `${currentYear}-12-31`;
      this.assetReport = null;
      this.error = null;
      this.expandedGroups = new Set();
      this.expandedAccounts = new Map();
      this.expandedTransactions = new Map();
    },
    formatCurrency(amount) {
      const absAmount = Math.abs(amount);
      const formatted = new Intl.NumberFormat('id-ID', {
        style: 'currency',
        currency: 'IDR',
        minimumFractionDigits: 0,
        maximumFractionDigits: 0
      }).format(absAmount);
      
      return amount < 0 ? `(${formatted})` : formatted;
    },
    formatDate(dateString) {
      const options = { year: 'numeric', month: 'short', day: 'numeric' };
      return new Date(dateString).toLocaleDateString('id-ID', options);
    },
    printReport() {
      window.print();
    },
    exportToExcel() {
      alert('Fitur export to Excel akan segera ditambahkan');
    }
  }
};
</script>

<style scoped>
@media print {
  .bg-gray-50 {
    background-color: white !important;
  }
  button {
    display: none !important;
  }
  .shadow-md {
    box-shadow: none !important;
  }
}
</style>
