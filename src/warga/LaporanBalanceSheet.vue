<template>
  <div class="p-6 bg-gray-50 min-h-screen">
    <!-- Header -->
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">Laporan Balance Sheet (Neraca)</h1>
      <p class="text-gray-600 mt-2">Laporan posisi keuangan perusahaan</p>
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
            Tanggal Awal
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
            Tanggal Akhir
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
          @click="fetchBalanceSheet"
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

    <!-- Balance Sheet Report -->
    <div v-if="balanceSheet && !loading" class="space-y-6">
      <!-- Company Info -->
      <div class="bg-white rounded-lg shadow-md p-6">
        <div class="text-center">
          <h2 class="text-2xl font-bold text-gray-800">{{ balanceSheet.company.name }}</h2>
          <p class="text-gray-600 mt-1">Balance Sheet (Neraca)</p>
          <p class="text-gray-600">Periode: {{ formatDate(balanceSheet.filters.date_from) }} s/d {{ formatDate(balanceSheet.filters.date_to) }}</p>
        </div>
      </div>

      <!-- Assets Section -->
      <div class="bg-white rounded-lg shadow-md overflow-hidden">
        <div class="bg-blue-600 text-white px-6 py-4">
          <h3 class="text-xl font-bold">ASET (ASSETS)</h3>
        </div>
        <div class="overflow-x-auto">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Aksi</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Kode</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Akun</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tipe</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Debit</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Credit</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Balance</th>
              </tr>
            </thead>
            <tbody class="bg-white divide-y divide-gray-200">
              <template v-for="asset in balanceSheet.balance_sheet_lines.assets" :key="asset.id">
                <tr class="hover:bg-gray-50">
                  <td class="px-6 py-4 whitespace-nowrap text-sm">
                    <button @click="toggleExpand('assets', asset.code)" class="text-gray-600 hover:text-gray-900">
                      <span v-if="isExpanded('assets', asset.code)">▾</span>
                      <span v-else>▸</span>
                    </button>
                  </td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ asset.code }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ asset.name }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-600">{{ asset.type }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900">{{ formatCurrency(asset.debit) }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900">{{ formatCurrency(asset.credit) }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right font-semibold text-gray-900">{{ formatCurrency(asset.balance) }}</td>
                </tr>
                <tr v-show="isExpanded('assets', asset.code)">
                  <td colspan="7" class="px-6 py-2 bg-blue-50">
                    <div class="text-sm text-gray-700 font-semibold mb-2">
                      Detail transaksi untuk akun {{ asset.code }} - {{ asset.name }}
                    </div>
                    <div class="overflow-x-auto">
                      <table class="min-w-full">
                        <thead>
                          <tr class="text-xs text-gray-500">
                            <th class="px-3 py-2 text-left">Tanggal</th>
                            <th class="px-3 py-2 text-left">Kode</th>
                            <th class="px-3 py-2 text-left">Nama Akun</th>
                            <th class="px-3 py-2 text-right">Debit</th>
                            <th class="px-3 py-2 text-right">Credit</th>
                            <th class="px-3 py-2 text-right">Balance</th>
                          </tr>
                        </thead>
                        <tbody>
                          <tr v-for="line in filteredReportLines(asset.code)" :key="'asset-line-' + line.id" class="text-sm">
                            <td class="px-3 py-1">{{ formatDate(line.date) }}</td>
                            <td class="px-3 py-1">{{ line.account_code }}</td>
                            <td class="px-3 py-1">{{ line.account_name }}</td>
                            <td class="px-3 py-1 text-right">{{ formatCurrency(line.debit) }}</td>
                            <td class="px-3 py-1 text-right">{{ formatCurrency(line.credit) }}</td>
                            <td class="px-3 py-1 text-right" :class="line.balance >= 0 ? 'text-green-600' : 'text-red-600'">{{ formatCurrency(line.balance) }}</td>
                          </tr>
                          <tr v-if="filteredReportLines(asset.code).length === 0">
                            <td colspan="6" class="px-3 py-2 text-gray-500">Tidak ada detail transaksi untuk akun ini.</td>
                          </tr>
                        </tbody>
                      </table>
                    </div>
                  </td>
                </tr>
              </template>
              <tr class="bg-blue-50 font-bold">
                <td colspan="5" class="px-6 py-4 text-right text-gray-900">Total Aset:</td>
                <td class="px-6 py-4 text-right text-gray-900">{{ formatCurrency(balanceSheet.summary.total_assets) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Liabilities Section -->
      <div class="bg-white rounded-lg shadow-md overflow-hidden">
        <div class="bg-orange-600 text-white px-6 py-4">
          <h3 class="text-xl font-bold">LIABILITAS (LIABILITIES)</h3>
        </div>
        <div class="overflow-x-auto">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Aksi</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Kode</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Akun</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tipe</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Debit</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Credit</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Balance</th>
              </tr>
            </thead>
            <tbody class="bg-white divide-y divide-gray-200">
              <template v-for="liability in balanceSheet.balance_sheet_lines.liabilities" :key="liability.id">
                <tr class="hover:bg-gray-50">
                  <td class="px-6 py-4 whitespace-nowrap text-sm">
                    <button @click="toggleExpand('liabilities', liability.code)" class="text-gray-600 hover:text-gray-900">
                      <span v-if="isExpanded('liabilities', liability.code)">▾</span>
                      <span v-else>▸</span>
                    </button>
                  </td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ liability.code }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ liability.name }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-600">{{ liability.type }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900">{{ formatCurrency(liability.debit) }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900">{{ formatCurrency(liability.credit) }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right font-semibold text-gray-900">{{ formatCurrency(liability.balance) }}</td>
                </tr>
                <tr v-show="isExpanded('liabilities', liability.code)">
                  <td colspan="7" class="px-6 py-2 bg-orange-50">
                    <div class="text-sm text-gray-700 font-semibold mb-2">
                      Detail transaksi untuk akun {{ liability.code }} - {{ liability.name }}
                    </div>
                    <div class="overflow-x-auto">
                      <table class="min-w-full">
                        <thead>
                          <tr class="text-xs text-gray-500">
                            <th class="px-3 py-2 text-left">Tanggal</th>
                            <th class="px-3 py-2 text-left">Kode</th>
                            <th class="px-3 py-2 text-left">Nama Akun</th>
                            <th class="px-3 py-2 text-right">Debit</th>
                            <th class="px-3 py-2 text-right">Credit</th>
                            <th class="px-3 py-2 text-right">Balance</th>
                          </tr>
                        </thead>
                        <tbody>
                          <tr v-for="line in filteredReportLines(liability.code)" :key="'liab-line-' + line.id" class="text-sm">
                            <td class="px-3 py-1">{{ formatDate(line.date) }}</td>
                            <td class="px-3 py-1">{{ line.account_code }}</td>
                            <td class="px-3 py-1">{{ line.account_name }}</td>
                            <td class="px-3 py-1 text-right">{{ formatCurrency(line.debit) }}</td>
                            <td class="px-3 py-1 text-right">{{ formatCurrency(line.credit) }}</td>
                            <td class="px-3 py-1 text-right" :class="line.balance >= 0 ? 'text-green-600' : 'text-red-600'">{{ formatCurrency(line.balance) }}</td>
                          </tr>
                          <tr v-if="filteredReportLines(liability.code).length === 0">
                            <td colspan="6" class="px-3 py-2 text-gray-500">Tidak ada detail transaksi untuk akun ini.</td>
                          </tr>
                        </tbody>
                      </table>
                    </div>
                  </td>
                </tr>
              </template>
              <tr class="bg-orange-50 font-bold">
                <td colspan="5" class="px-6 py-4 text-right text-gray-900">Total Liabilitas:</td>
                <td class="px-6 py-4 text-right text-gray-900">{{ formatCurrency(balanceSheet.summary.total_liabilities) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Equity Section -->
      <div class="bg-white rounded-lg shadow-md overflow-hidden">
        <div class="bg-green-600 text-white px-6 py-4">
          <h3 class="text-xl font-bold">EKUITAS (EQUITY)</h3>
        </div>
        <div class="overflow-x-auto">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Aksi</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Kode</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Akun</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tipe</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Debit</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Credit</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Balance</th>
              </tr>
            </thead>
            <tbody class="bg-white divide-y divide-gray-200">
              <template v-for="equity in balanceSheet.balance_sheet_lines.equity" :key="equity.id">
                <tr class="hover:bg-gray-50">
                  <td class="px-6 py-4 whitespace-nowrap text-sm">
                    <button @click="toggleExpand('equity', equity.code)" class="text-gray-600 hover:text-gray-900">
                      <span v-if="isExpanded('equity', equity.code)">▾</span>
                      <span v-else>▸</span>
                    </button>
                  </td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ equity.code }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ equity.name }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-600">{{ equity.type }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900">{{ formatCurrency(equity.debit) }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900">{{ formatCurrency(equity.credit) }}</td>
                  <td class="px-6 py-4 whitespace-nowrap text-sm text-right font-semibold text-gray-900">{{ formatCurrency(equity.balance) }}</td>
                </tr>
                <tr v-show="isExpanded('equity', equity.code)">
                  <td colspan="7" class="px-6 py-2 bg-green-50">
                    <div class="text-sm text-gray-700 font-semibold mb-2">
                      Detail transaksi untuk akun {{ equity.code }} - {{ equity.name }}
                    </div>
                    <div class="overflow-x-auto">
                      <table class="min-w-full">
                        <thead>
                          <tr class="text-xs text-gray-500">
                            <th class="px-3 py-2 text-left">Tanggal</th>
                            <th class="px-3 py-2 text-left">Kode</th>
                            <th class="px-3 py-2 text-left">Nama Akun</th>
                            <th class="px-3 py-2 text-right">Debit</th>
                            <th class="px-3 py-2 text-right">Credit</th>
                            <th class="px-3 py-2 text-right">Balance</th>
                          </tr>
                        </thead>
                        <tbody>
                          <tr v-for="line in filteredReportLines(equity.code)" :key="'eq-line-' + line.id" class="text-sm">
                            <td class="px-3 py-1">{{ formatDate(line.date) }}</td>
                            <td class="px-3 py-1">{{ line.account_code }}</td>
                            <td class="px-3 py-1">{{ line.account_name }}</td>
                            <td class="px-3 py-1 text-right">{{ formatCurrency(line.debit) }}</td>
                            <td class="px-3 py-1 text-right">{{ formatCurrency(line.credit) }}</td>
                            <td class="px-3 py-1 text-right" :class="line.balance >= 0 ? 'text-green-600' : 'text-red-600'">{{ formatCurrency(line.balance) }}</td>
                          </tr>
                          <tr v-if="filteredReportLines(equity.code).length === 0">
                            <td colspan="6" class="px-3 py-2 text-gray-500">Tidak ada detail transaksi untuk akun ini.</td>
                          </tr>
                        </tbody>
                      </table>
                    </div>
                  </td>
                </tr>
              </template>
              <tr class="bg-green-50 font-bold">
                <td colspan="5" class="px-6 py-4 text-right text-gray-900">Total Ekuitas:</td>
                <td class="px-6 py-4 text-right text-gray-900">{{ formatCurrency(balanceSheet.summary.total_equity) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- Summary Section -->
      <div class="bg-white rounded-lg shadow-md p-6">
        <h3 class="text-xl font-bold text-gray-800 mb-4">Ringkasan</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="bg-blue-50 p-4 rounded-lg">
            <p class="text-sm text-gray-600">Total Aset</p>
            <p class="text-2xl font-bold text-blue-600">{{ formatCurrency(balanceSheet.summary.total_assets) }}</p>
          </div>
          <div class="bg-orange-50 p-4 rounded-lg">
            <p class="text-sm text-gray-600">Total Liabilitas</p>
            <p class="text-2xl font-bold text-orange-600">{{ formatCurrency(balanceSheet.summary.total_liabilities) }}</p>
          </div>
          <div class="bg-green-50 p-4 rounded-lg">
            <p class="text-sm text-gray-600">Total Ekuitas</p>
            <p class="text-2xl font-bold text-green-600">{{ formatCurrency(balanceSheet.summary.total_equity) }}</p>
          </div>
          <div class="bg-purple-50 p-4 rounded-lg">
            <p class="text-sm text-gray-600">Total Liabilitas + Ekuitas</p>
            <p class="text-2xl font-bold text-purple-600">{{ formatCurrency(balanceSheet.summary.total_liabilities_equity) }}</p>
          </div>
        </div>
        <div class="mt-4 p-4 rounded-lg" :class="balanceSheet.summary.balanced ? 'bg-green-100' : 'bg-red-100'">
          <div class="flex items-center justify-between">
            <p class="font-semibold" :class="balanceSheet.summary.balanced ? 'text-green-800' : 'text-red-800'">
              Status: {{ balanceSheet.summary.balanced ? 'Balanced ✓' : 'Not Balanced ✗' }}
            </p>
            <p v-if="!balanceSheet.summary.balanced" class="text-red-800">
              Difference: {{ formatCurrency(balanceSheet.summary.difference) }}
            </p>
          </div>
        </div>
      </div>

      <!-- Report Lines (Detail Transaksi) -->
      <div class="bg-white rounded-lg shadow-md overflow-hidden">
        <div class="bg-gray-700 text-white px-6 py-4 flex justify-between items-center">
          <h3 class="text-xl font-bold">Detail Transaksi</h3>
          <button 
            @click="showReportLines = !showReportLines"
            class="px-4 py-2 bg-gray-600 hover:bg-gray-500 rounded-lg transition-colors"
          >
            {{ showReportLines ? 'Sembunyikan' : 'Tampilkan' }}
          </button>
        </div>
        <div v-if="showReportLines" class="overflow-x-auto">
          <table class="min-w-full divide-y divide-gray-200">
            <thead class="bg-gray-50">
              <tr>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Tanggal</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Kode</th>
                <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Akun</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Debit</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Credit</th>
                <th class="px-6 py-3 text-right text-xs font-medium text-gray-500 uppercase tracking-wider">Balance</th>
              </tr>
            </thead>
            <tbody class="bg-white divide-y divide-gray-200">
              <tr v-for="line in balanceSheet.report_lines" :key="line.id" class="hover:bg-gray-50">
                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ formatDate(line.date) }}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ line.account_code }}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{{ line.account_name }}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900">{{ formatCurrency(line.debit) }}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-right text-gray-900">{{ formatCurrency(line.credit) }}</td>
                <td class="px-6 py-4 whitespace-nowrap text-sm text-right font-semibold" :class="line.balance >= 0 ? 'text-green-600' : 'text-red-600'">
                  {{ formatCurrency(line.balance) }}
                </td>
              </tr>
            </tbody>
          </table>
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
  name: 'LaporanBalanceSheet',
  data() {
    return {
      filters: {
        company_id: '',
        date_from: '',
        date_to: ''
      },
      balanceSheet: null,
      loading: false,
      error: null,
      showReportLines: false,
      expanded: {
        assets: new Set(),
        liabilities: new Set(),
        equity: new Set()
      }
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
    async fetchBalanceSheet() {
      this.loading = true;
      this.error = null;

      try {
        const payload = {
          company_id: parseInt(this.filters.company_id),
          date_from: this.filters.date_from,
          date_to: this.filters.date_to
        };

        const response = await axios.post(`${BASE_URL}api/balance_sheet/by_company`, payload, {
          headers: {
            'Content-Type': 'application/json',
            // 'Authorization': `Bearer ${localStorage.getItem('token')}`
          }
        });

        console.log('Balance Sheet Response:', response.data);
        if (response.data.status === 'success') {
          this.balanceSheet = response.data;
        } else {
          this.error = 'Gagal mengambil data balance sheet';
        }
      } catch (err) {
        console.error('Error fetching balance sheet:', err);
        this.error = err.response?.data?.message || 'Terjadi kesalahan saat mengambil data';
      } finally {
        this.loading = false;
      }
    },
    toggleExpand(section, accountCode) {
      const set = this.expanded[section];
      if (set.has(accountCode)) {
        set.delete(accountCode);
      } else {
        set.add(accountCode);
      }
      // force reactivity for Set changes
      this.expanded = {
        assets: new Set(this.expanded.assets),
        liabilities: new Set(this.expanded.liabilities),
        equity: new Set(this.expanded.equity)
      };
    },
    isExpanded(section, accountCode) {
      return this.expanded[section]?.has(accountCode);
    },
    filteredReportLines(accountCode) {
      if (!this.balanceSheet?.report_lines) return [];
      return this.balanceSheet.report_lines.filter(l => String(l.account_code) === String(accountCode));
    },
    resetFilters() {
      const now = new Date();
      const currentYear = now.getFullYear();
      this.filters.company_id = '';
      this.filters.date_from = `${currentYear}-01-01`;
      this.filters.date_to = `${currentYear}-12-31`;
      this.balanceSheet = null;
      this.error = null;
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
      const options = { year: 'numeric', month: 'long', day: 'numeric' };
      return new Date(dateString).toLocaleDateString('id-ID', options);
    },
    printReport() {
      window.print();
    },
    exportToExcel() {
      // TODO: Implement Excel export functionality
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
}
</style>
