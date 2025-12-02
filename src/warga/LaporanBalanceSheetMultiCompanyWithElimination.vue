<template>
  <div class="p-6 bg-gray-50 min-h-screen">
    <div class="mb-6">
      <h1 class="text-3xl font-bold text-gray-800">Laporan Balance Sheet Multi Company With Eliminasi</h1>
      <p class="text-gray-600 mt-2">Struktur: Asset, Liability, Equity, Income, Expense - Dengan Eliminasi</p>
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
      
      <!-- Elimination Accounts Search -->
      <div class="mt-4">
        <label class="block text-sm font-medium text-gray-700 mb-2">Cari Account Code Eliminasi</label>
        <div class="flex gap-2">
          <input v-model="searchAccount" @keyup.enter="searchAccounts" placeholder="Ketik kode/nama akun..." class="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent" />
          <button @click="searchAccounts" class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors">Cari</button>
        </div>
        <div v-if="accountSearchResults.length" class="mt-2 border border-gray-300 rounded-lg bg-white shadow-sm p-2 max-h-48 overflow-auto">
          <div v-for="acc in accountSearchResults" :key="acc.id" class="flex items-center gap-2 py-2 hover:bg-gray-50 px-2 rounded">
            <span class="font-mono text-sm font-semibold">{{ acc.code }}</span>
            <span class="text-sm text-gray-700">{{ acc.name }}</span>
            <span class="text-xs text-gray-500 ml-2">{{ acc.type_label }}</span>
            <button @click="addEliminationAccount(acc)" class="ml-auto px-3 py-1 bg-green-600 text-white text-xs rounded hover:bg-green-700">Tambah</button>
          </div>
        </div>
        <div v-if="filters.elimination_account_codes.length" class="mt-3">
          <label class="block text-sm font-medium text-gray-700 mb-2">Akun Eliminasi Terpilih</label>
          <div class="flex flex-wrap gap-2">
            <span v-for="code in filters.elimination_account_codes" :key="code" class="bg-red-100 text-red-800 px-3 py-1 rounded-full text-sm flex items-center gap-2 border border-red-300">
              {{ code }}
              <button @click="removeEliminationAccount(code)" class="text-red-600 hover:text-red-800 font-bold">&times;</button>
            </span>
          </div>
        </div>
      </div>

      <div class="mt-4 flex gap-3">
        <button @click="fetchReport" :disabled="loading || !filters.company_ids.length || !filters.date_from || !filters.date_to" class="px-6 py-2 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 disabled:bg-gray-400 disabled:cursor-not-allowed transition-colors">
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
          <h2 class="text-2xl font-bold text-gray-900 uppercase">LAPORAN POSISI KEUANGAN - DENGAN ELIMINASI</h2>
          <p class="text-gray-600 mt-2">Periode: {{ formatDate(report.filters.date_from) }} s/d {{ formatDate(report.filters.date_to) }}</p>
          <p class="text-sm text-gray-500 mt-1">Total Perusahaan: {{ report.total_companies }}</p>
          <div v-if="report.elimination_accounts && report.elimination_accounts.length" class="mt-3">
            <p class="text-sm font-semibold text-red-700">Akun Eliminasi: {{ report.elimination_accounts.length }} akun</p>
          </div>
        </div>
      </div>

      <!-- Elimination Accounts Display -->
      <div v-if="report.elimination_accounts && report.elimination_accounts.length" class="bg-red-50 rounded-lg shadow-md p-6 mb-6 border-2 border-red-300">
        <h3 class="text-lg font-bold text-red-900 mb-3">Akun Yang Dieliminasi ({{ report.elimination_accounts.length }} akun)</h3>
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-2">
          <div v-for="acc in report.elimination_accounts" :key="acc.id" class="bg-white p-3 rounded border border-red-200">
            <div class="font-mono text-sm font-bold text-red-700">{{ acc.code }}</div>
            <div class="text-xs text-gray-700">{{ acc.name }}</div>
            <div class="text-xs text-gray-500">{{ acc.company_name }}</div>
          </div>
        </div>
      </div>

      <!-- Per Company Reports -->
      <div v-for="(companyData, idx) in report.per_company" :key="companyData.company.id" class="bg-white rounded-lg shadow-md p-6 mb-6">
        <div class="border-b-2 border-gray-300 pb-4 mb-4">
          <h3 class="text-xl font-bold text-gray-900">{{ companyData.company.name }}</h3>
          <p class="text-sm text-gray-500">Company ID: {{ companyData.company.id }}</p>
        </div>

        <!-- Sections for this company -->
        <SectionBlock title="ASSET" color="blue" section="assets" :block="{ groups: getAssetsGroups(companyData), grand_total: (companyData.report?.assets || companyData.assets)?.grand_total }" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <SectionBlock title="LIABILITY" color="orange" section="liabilities" :block="{ groups: getLiabilitiesGroups(companyData), grand_total: (companyData.report?.liabilities || companyData.liabilities)?.grand_total }" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <SectionBlock title="EQUITY" color="green" section="equity" :block="{ groups: getEquityGroups(companyData), grand_total: (companyData.report?.equity || companyData.equity)?.grand_total }" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <!-- Income & Expense (P&L) -->
        <div class="bg-white rounded-lg shadow-md overflow-hidden mt-6">
          <div class="bg-purple-900 text-white px-6 py-4">
            <h3 class="text-2xl font-bold uppercase">PROFIT &amp; LOSS</h3>
          </div>
          <div class="divide-y divide-gray-300">
            <div class="bg-purple-100 border-t-2 border-purple-300">
              <div class="px-6 py-3 text-gray-900 font-bold">Pendapatan (Income)</div>
              <div class="px-6 pb-4">
                <div v-if="!getIncomeGroups(companyData) || !getIncomeGroups(companyData).length" class="text-center py-4 text-gray-500">
                  Tidak ada data income untuk perusahaan ini
                </div>
                <template v-for="grp in getIncomeGroups(companyData)" :key="'inc-' + (grp.group_id || grp.group_name)">
                  <div class="mb-4">
                    <div @click="toggleGroup(idx, 'income', grp.group_id || grp.group_name)" class="bg-purple-600 text-white px-4 py-2 cursor-pointer hover:bg-purple-700 transition-colors flex items-center justify-between">
                      <div class="flex items-center space-x-2">
                        <span class="font-bold">{{ isGroupExpanded(idx, 'income', grp.group_id || grp.group_name) ? '▼' : '▶' }}</span>
                        <span class="font-semibold">{{ grp.group_name }}</span>
                      </div>
                      <div class="text-right">
                        <span class="text-xs">Ending Balance</span>
                        <div class="font-bold">{{ formatCurrency(grp.ending_balance) }}</div>
                      </div>
                    </div>
                    <div v-show="isGroupExpanded(idx, 'income', grp.group_id || grp.group_name)" class="mt-2">
                      <GroupBlock :group="grp" section="income" color="purple" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />
                    </div>
                  </div>
                </template>
              </div>
            </div>
            <div class="bg-pink-100 border-t-2 border-pink-300">
              <div class="px-6 py-3 text-gray-900 font-bold">Biaya (Expense)</div>
              <div class="px-6 pb-4">
                <div v-if="!getExpenseGroups(companyData) || !getExpenseGroups(companyData).length" class="text-center py-4 text-gray-500">
                  Tidak ada data expense untuk perusahaan ini
                </div>
                <template v-for="grp in getExpenseGroups(companyData)" :key="'exp-' + (grp.group_id || grp.group_name)">
                  <div class="mb-4">
                    <div @click="toggleGroup(idx, 'expense', grp.group_id || grp.group_name)" class="bg-pink-600 text-white px-4 py-2 cursor-pointer hover:bg-pink-700 transition-colors flex items-center justify-between">
                      <div class="flex items-center space-x-2">
                        <span class="font-bold">{{ isGroupExpanded(idx, 'expense', grp.group_id || grp.group_name) ? '▼' : '▶' }}</span>
                        <span class="font-semibold">{{ grp.group_name }}</span>
                      </div>
                      <div class="text-right">
                        <span class="text-xs">Ending Balance</span>
                        <div class="font-bold">{{ formatCurrency(grp.ending_balance) }}</div>
                      </div>
                    </div>
                    <div v-show="isGroupExpanded(idx, 'expense', grp.group_id || grp.group_name)" class="mt-2">
                      <GroupBlock :group="grp" section="expense" color="pink" :expanded="expanded[idx]" @toggle-group="(section, groupId) => toggleGroup(idx, section, groupId)" @toggle-account="(section, groupId, accountId) => toggleAccount(idx, section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleTransactions(idx, section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isGroupExpanded(idx, section, groupId)" :is-account-expanded="(section, groupId, accountId) => isAccountExpanded(idx, section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isTransactionsExpanded(idx, section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />
                    </div>
                  </div>
                </template>
              </div>
            </div>
          </div>
          <div class="bg-purple-50 px-6 py-4 border-t">
            <div class="flex items-center justify-between">
              <div class="text-gray-800 font-semibold">Net Profit/Loss</div>
              <div :class="getPnlNet(companyData) >= 0 ? 'text-green-700' : 'text-red-700'" class="text-xl font-bold">{{ formatCurrency(getPnlNet(companyData)) }}</div>
            </div>
          </div>
        </div>

        <!-- Summary per company -->
        <div class="bg-white rounded-lg shadow-md p-6 mt-6">
          <h3 class="text-xl font-bold text-gray-800 mb-4">Ringkasan - {{ companyData.company.name }}</h3>
          <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
            <div class="bg-blue-50 p-4 rounded-lg">
              <p class="text-sm text-gray-600">Aset (Ending)</p>
              <p class="text-2xl font-bold text-blue-700">{{ formatCurrency(getAssetsEnd(companyData)) }}</p>
            </div>
            <div class="bg-orange-50 p-4 rounded-lg">
              <p class="text-sm text-gray-600">Liabilitas (Ending)</p>
              <p class="text-2xl font-bold text-orange-700">{{ formatCurrency(getLiabilitiesEnd(companyData)) }}</p>
            </div>
            <div class="bg-green-50 p-4 rounded-lg">
              <p class="text-sm text-gray-600">Ekuitas (Ending)</p>
              <p class="text-2xl font-bold text-green-700">{{ formatCurrency(getEquityEnd(companyData)) }}</p>
            </div>
            <div :class="[getPnlNet(companyData) >= 0 ? 'bg-purple-50' : 'bg-pink-50', 'p-4', 'rounded-lg']">
              <p class="text-sm text-gray-600">Profit/Loss (Net)</p>
              <p :class="['text-2xl', 'font-bold', getPnlNet(companyData) >= 0 ? 'text-green-700' : 'text-red-700']">{{ formatCurrency(getPnlNet(companyData)) }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Consolidated Report (After Elimination) -->
      <div v-if="consolidatedReport" class="bg-gradient-to-r from-green-50 to-teal-50 rounded-lg shadow-lg p-8 border-4 border-green-400">
        <div class="text-center border-b-4 border-green-500 pb-4 mb-6">
          <h2 class="text-3xl font-bold text-green-900 uppercase">LAPORAN KONSOLIDASI (SETELAH ELIMINASI)</h2>
          <p class="text-lg text-green-700 mt-2">Agregasi Semua Perusahaan - Sudah Dieliminasi</p>
          <p class="text-sm text-green-600 mt-1">Total {{ report.total_companies }} Perusahaan</p>
          <p class="text-sm text-red-600 font-semibold mt-1">{{ report.elimination_accounts?.length || 0 }} Akun Dieliminasi</p>
        </div>

        <!-- Consolidated Sections -->
        <SectionBlock title="ASSET (CONSOLIDATED)" color="blue" section="assets" :block="consolidatedReport.assets" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <SectionBlock title="LIABILITY (CONSOLIDATED)" color="orange" section="liabilities" :block="consolidatedReport.liabilities" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <SectionBlock title="EQUITY (CONSOLIDATED)" color="green" section="equity" :block="consolidatedReport.equity" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />

        <!-- Consolidated P&L -->
        <div class="bg-white rounded-lg shadow-md overflow-hidden mt-6">
          <div class="bg-purple-900 text-white px-6 py-4">
            <h3 class="text-2xl font-bold uppercase">
              PROFIT &amp; LOSS (CONSOLIDATED)
              <span v-if="consolidatedFallback.income || consolidatedFallback.expense" class="ml-2 align-middle text-xs px-2 py-1 rounded bg-yellow-100 text-yellow-800 border border-yellow-300">Consolidated (no grouping)</span>
            </h3>
          </div>
          <div class="divide-y divide-gray-300">
            <div class="bg-purple-100 border-t-2 border-purple-300">
              <div class="px-6 py-3 text-gray-900 font-bold">
                Pendapatan (Income)
                <span v-if="consolidatedFallback.income" class="ml-2 align-middle text-xs px-2 py-0.5 rounded bg-yellow-100 text-yellow-800 border border-yellow-300">Consolidated (no grouping)</span>
              </div>
              <div class="px-6 pb-4">
                <template v-for="grp in consolidatedReport.income.groups" :key="'cons-inc-' + (grp.group_id || grp.group_name)">
                  <div class="mb-4">
                    <div @click="toggleConsolidatedGroup('income', grp.group_id || grp.group_name)" class="bg-purple-600 text-white px-4 py-2 cursor-pointer hover:bg-purple-700 transition-colors flex items-center justify-between">
                      <div class="flex items-center space-x-2">
                        <span class="font-bold">{{ isConsolidatedGroupExpanded('income', grp.group_id || grp.group_name) ? '▼' : '▶' }}</span>
                        <span class="font-semibold">{{ grp.group_name }}</span>
                      </div>
                      <div class="text-right">
                        <span class="text-xs">Ending Balance</span>
                        <div class="font-bold">{{ formatCurrency(grp.ending_balance) }}</div>
                      </div>
                    </div>
                    <div v-show="isConsolidatedGroupExpanded('income', grp.group_id || grp.group_name)" class="mt-2">
                      <GroupBlock :group="grp" section="income" color="purple" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />
                    </div>
                  </div>
                </template>
              </div>
            </div>
            <div class="bg-pink-100 border-t-2 border-pink-300">
              <div class="px-6 py-3 text-gray-900 font-bold">
                Biaya (Expense)
                <span v-if="consolidatedFallback.expense" class="ml-2 align-middle text-xs px-2 py-0.5 rounded bg-yellow-100 text-yellow-800 border border-yellow-300">Consolidated (no grouping)</span>
              </div>
              <div class="px-6 pb-4">
                <template v-for="grp in consolidatedReport.expense.groups" :key="'cons-exp-' + (grp.group_id || grp.group_name)">
                  <div class="mb-4">
                    <div @click="toggleConsolidatedGroup('expense', grp.group_id || grp.group_name)" class="bg-pink-600 text-white px-4 py-2 cursor-pointer hover:bg-pink-700 transition-colors flex items-center justify-between">
                      <div class="flex items-center space-x-2">
                        <span class="font-bold">{{ isConsolidatedGroupExpanded('expense', grp.group_id || grp.group_name) ? '▼' : '▶' }}</span>
                        <span class="font-semibold">{{ grp.group_name }}</span>
                      </div>
                      <div class="text-right">
                        <span class="text-xs">Ending Balance</span>
                        <div class="font-bold">{{ formatCurrency(grp.ending_balance) }}</div>
                      </div>
                    </div>
                    <div v-show="isConsolidatedGroupExpanded('expense', grp.group_id || grp.group_name)" class="mt-2">
                      <GroupBlock :group="grp" section="expense" color="pink" :expanded="consolidatedExpanded" @toggle-group="(section, groupId) => toggleConsolidatedGroup(section, groupId)" @toggle-account="(section, groupId, accountId) => toggleConsolidatedAccount(section, groupId, accountId)" @toggle-transactions="(section, groupId, accountId, type) => toggleConsolidatedTransactions(section, groupId, accountId, type)" :is-group-expanded="(section, groupId) => isConsolidatedGroupExpanded(section, groupId)" :is-account-expanded="(section, groupId, accountId) => isConsolidatedAccountExpanded(section, groupId, accountId)" :is-transactions-expanded="(section, groupId, accountId, type) => isConsolidatedTransactionsExpanded(section, groupId, accountId, type)" :format-currency="formatCurrency" :format-date="formatDate" />
                    </div>
                  </div>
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
        <div class="bg-white rounded-lg shadow-md p-6 mt-6 border-2 border-green-400">
          <h3 class="text-xl font-bold text-green-900 mb-4">Ringkasan Konsolidasi (Setelah Eliminasi)</h3>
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
import axios from '../user/axios.js';
import SectionBlock from '../warga/components/SectionBlock.vue';
import GroupBlock from '../warga/components/GroupBlock.vue';

export default {
  name: 'LaporanBalanceSheetMultiCompanyWithElimination',
  components: { SectionBlock, GroupBlock },
  data() {
    return {
      filters: {
        company_ids: [],
        date_from: '',
        date_to: '',
        elimination_account_codes: [],
        elimination_account_ids: []
      },
      companies: [],
      searchAccount: '',
      accountSearchResults: [],
      loading: false,
      error: '',
      report: null,
      expanded: [],
      consolidatedReport: null,
      consolidatedExpanded: null,
      consolidatedFallback: { income: false, expense: false }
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
        const res = await axios.get('/api/balance_sheet/companies');
        this.companies = res.data?.companies || [];
        if (this.companies.length) {
          this.filters.company_ids = [this.companies[0].id];
        }
      } catch (e) {
        this.error = 'Gagal memuat daftar perusahaan';
      }
    },
    async searchAccounts() {
      if (!this.searchAccount || !this.filters.company_ids.length) {
        this.accountSearchResults = [];
        return;
      }
      try {
        const company_id = this.filters.company_ids[0];
        const res = await axios.post('/api/balance_sheet/accounts/list', {
          company_id,
          search: this.searchAccount,
          limit: 200
        });
        this.accountSearchResults = res.data?.accounts || [];
      } catch (e) {
        this.accountSearchResults = [];
      }
    },
    addEliminationAccount(acc) {
      if (!this.filters.elimination_account_codes.includes(acc.code)) {
        this.filters.elimination_account_codes.push(acc.code);
        this.filters.elimination_account_ids.push(acc.id);
      }
      this.accountSearchResults = [];
      this.searchAccount = '';
    },
    removeEliminationAccount(code) {
      const idx = this.filters.elimination_account_codes.indexOf(code);
      if (idx !== -1) {
        this.filters.elimination_account_codes.splice(idx, 1);
        this.filters.elimination_account_ids.splice(idx, 1);
      }
    },
    async fetchReport() {
      this.loading = true;
      this.error = '';
      this.report = null;
      try {
        const payload = {
          company_ids: this.filters.company_ids,
          date_from: this.filters.date_from,
          date_to: this.filters.date_to,
          elimination_account_codes: this.filters.elimination_account_codes,
          elimination_account_ids: this.filters.elimination_account_ids
        };
        const res = await axios.post('/api/balance_sheet/financial/with_elimination', payload);
        if (res.data.status === 'success') {
          this.report = res.data;
          // Initialize expanded states for each company
          this.expanded = this.report.per_company.map(() => this._createExpandedState());
          // Auto expand first group for each company
          this.report.per_company.forEach((companyData, idx) => {
            const assets = this.getAssetsGroups(companyData) || [];
            if (assets.length) this.expanded[idx].groups.assets.add(assets[0].group_id || assets[0].group_name);
            const liabilities = this.getLiabilitiesGroups(companyData) || [];
            if (liabilities.length) this.expanded[idx].groups.liabilities.add(liabilities[0].group_id || liabilities[0].group_name);
            const equity = this.getEquityGroups(companyData) || [];
            if (equity.length) this.expanded[idx].groups.equity.add(equity[0].group_id || equity[0].group_name);
            const inc = this.getIncomeGroups(companyData) || [];
            if (inc.length) this.expanded[idx].groups.income.add(inc[0].group_id || inc[0].group_name);
            const exp = this.getExpenseGroups(companyData) || [];
            if (exp.length) this.expanded[idx].groups.expense.add(exp[0].group_id || exp[0].group_name);
          });
          this.expanded = [...this.expanded];
          
          // Generate consolidated report
          this.generateConsolidatedReport();
        } else {
          this.error = 'Gagal mengambil data';
        }
      } catch (e) {
        console.error('Fetch report error:', e);
        this.error = e.response?.data?.message || 'Gagal memuat laporan';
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
    toggleGroup(companyIdx, section, groupId) {
      const set = this.expanded[companyIdx].groups[section];
      if (set.has(groupId)) set.delete(groupId);
      else set.add(groupId);
      this.expanded = [...this.expanded];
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
      this.expanded = [...this.expanded];
    },
    isAccountExpanded(companyIdx, section, groupId, accountId) {
      return this.expanded[companyIdx]?.accounts[section]?.get(groupId)?.has(accountId) || false;
    },
    toggleTransactions(companyIdx, section, groupId, accountId, type) {
      const key = `${section}_${groupId}_${accountId}_${type}`;
      const curr = this.expanded[companyIdx].transactions.get(key) || false;
      this.expanded[companyIdx].transactions.set(key, !curr);
      this.expanded = [...this.expanded];
    },
    isTransactionsExpanded(companyIdx, section, groupId, accountId, type) {
      return this.expanded[companyIdx]?.transactions.get(`${section}_${groupId}_${accountId}_${type}`) || false;
    },
    formatCurrency(amount) {
      if (!amount && amount !== 0) return '-';
      return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(amount);
    },
    formatDate(dateStr) {
      if (!dateStr) return '';
      const d = new Date(dateStr);
      return d.toLocaleDateString('id-ID', { day: '2-digit', month: 'long', year: 'numeric' });
    },
    getAssetsEnd(companyData) {
      const data = companyData.report || companyData;
      return data?.assets?.grand_total?.ending_balance ?? 0;
    },
    getLiabilitiesEnd(companyData) {
      const data = companyData.report || companyData;
      return data?.liabilities?.grand_total?.ending_balance ?? 0;
    },
    getEquityEnd(companyData) {
      const data = companyData.report || companyData;
      return data?.equity?.grand_total?.ending_balance ?? 0;
    },
    getPnlNet(companyData) {
      const data = companyData.report || companyData;
      const nestedNet = data?.profit_loss?.profit_loss?.net_profit;
      const isProfit = data?.profit_loss?.profit_loss?.is_profit;
      let net = data?.profit_loss?.net_profit;
      if (typeof nestedNet === 'number') net = nestedNet;
      if (typeof isProfit === 'boolean' && net > 0 && isProfit === false) return -net;
      return net ?? 0;
    },
    // Fallback builders for all sections when API omits groups
    getAssetsGroups(companyData) {
      const data = companyData.report || companyData;
      const assets = data?.assets;
      if (!assets) return [];
      if (Array.isArray(assets.groups) && assets.groups.length) return assets.groups;
      if (Array.isArray(assets.accounts) && assets.accounts.length) {
        const normalized = assets.accounts.map((a, i) => ({
          account_id: a.account_id || a.account_code || `${a.account_name || 'ACC'}-${i}`,
          account_code: a.account_code,
          account_name: a.account_name,
          account_type: a.account_type,
          opening_debit: a.opening_debit || 0,
          opening_credit: a.opening_credit || 0,
          opening_balance: a.opening_balance || 0,
          period_debit: a.period_debit || 0,
          period_credit: a.period_credit || 0,
          period_balance: a.period_balance || 0,
          ending_debit: a.ending_debit || 0,
          ending_credit: a.ending_credit || 0,
          ending_balance: a.ending_balance || 0,
          opening_transactions: Array.isArray(a.opening_transactions) ? a.opening_transactions : [],
          period_transactions: Array.isArray(a.period_transactions) ? a.period_transactions : [],
          opening_transaction_count: a.opening_transaction_count || (Array.isArray(a.opening_transactions) ? a.opening_transactions.length : 0),
          period_transaction_count: a.period_transaction_count || (Array.isArray(a.period_transactions) ? a.period_transactions.length : 0)
        }));
        const totals = normalized.reduce((acc, a) => {
          acc.opening_debit += a.opening_debit || 0;
          acc.opening_credit += a.opening_credit || 0;
          acc.opening_balance += a.opening_balance || 0;
          acc.period_debit += a.period_debit || 0;
          acc.period_credit += a.period_credit || 0;
          acc.period_balance += a.period_balance || 0;
          acc.ending_debit += a.ending_debit || 0;
          acc.ending_credit += a.ending_credit || 0;
          acc.ending_balance += a.ending_balance || 0;
          return acc;
        }, { opening_debit:0, opening_credit:0, opening_balance:0, period_debit:0, period_credit:0, period_balance:0, ending_debit:0, ending_credit:0, ending_balance:0 });
        return [{
          group_id: 'assets-fallback',
          group_name: 'Assets (By Account Code)',
          group_code: 'AST',
          ...totals,
          accounts: normalized
        }];
      }
      return [];
    },
    getLiabilitiesGroups(companyData) {
      const data = companyData.report || companyData;
      const liabilities = data?.liabilities;
      if (!liabilities) return [];
      if (Array.isArray(liabilities.groups) && liabilities.groups.length) return liabilities.groups;
      if (Array.isArray(liabilities.accounts) && liabilities.accounts.length) {
        const normalized = liabilities.accounts.map((a, i) => ({
          account_id: a.account_id || a.account_code || `${a.account_name || 'ACC'}-${i}`,
          account_code: a.account_code,
          account_name: a.account_name,
          account_type: a.account_type,
          opening_debit: a.opening_debit || 0,
          opening_credit: a.opening_credit || 0,
          opening_balance: a.opening_balance || 0,
          period_debit: a.period_debit || 0,
          period_credit: a.period_credit || 0,
          period_balance: a.period_balance || 0,
          ending_debit: a.ending_debit || 0,
          ending_credit: a.ending_credit || 0,
          ending_balance: a.ending_balance || 0,
          opening_transactions: Array.isArray(a.opening_transactions) ? a.opening_transactions : [],
          period_transactions: Array.isArray(a.period_transactions) ? a.period_transactions : [],
          opening_transaction_count: a.opening_transaction_count || (Array.isArray(a.opening_transactions) ? a.opening_transactions.length : 0),
          period_transaction_count: a.period_transaction_count || (Array.isArray(a.period_transactions) ? a.period_transactions.length : 0)
        }));
        const totals = normalized.reduce((acc, a) => {
          acc.opening_debit += a.opening_debit || 0;
          acc.opening_credit += a.opening_credit || 0;
          acc.opening_balance += a.opening_balance || 0;
          acc.period_debit += a.period_debit || 0;
          acc.period_credit += a.period_credit || 0;
          acc.period_balance += a.period_balance || 0;
          acc.ending_debit += a.ending_debit || 0;
          acc.ending_credit += a.ending_credit || 0;
          acc.ending_balance += a.ending_balance || 0;
          return acc;
        }, { opening_debit:0, opening_credit:0, opening_balance:0, period_debit:0, period_credit:0, period_balance:0, ending_debit:0, ending_credit:0, ending_balance:0 });
        return [{
          group_id: 'liabilities-fallback',
          group_name: 'Liabilities (By Account Code)',
          group_code: 'LIA',
          ...totals,
          accounts: normalized
        }];
      }
      return [];
    },
    getEquityGroups(companyData) {
      const data = companyData.report || companyData;
      const equity = data?.equity;
      if (!equity) return [];
      if (Array.isArray(equity.groups) && equity.groups.length) return equity.groups;
      if (Array.isArray(equity.accounts) && equity.accounts.length) {
        const normalized = equity.accounts.map((a, i) => ({
          account_id: a.account_id || a.account_code || `${a.account_name || 'ACC'}-${i}`,
          account_code: a.account_code,
          account_name: a.account_name,
          account_type: a.account_type,
          opening_debit: a.opening_debit || 0,
          opening_credit: a.opening_credit || 0,
          opening_balance: a.opening_balance || 0,
          period_debit: a.period_debit || 0,
          period_credit: a.period_credit || 0,
          period_balance: a.period_balance || 0,
          ending_debit: a.ending_debit || 0,
          ending_credit: a.ending_credit || 0,
          ending_balance: a.ending_balance || 0,
          opening_transactions: Array.isArray(a.opening_transactions) ? a.opening_transactions : [],
          period_transactions: Array.isArray(a.period_transactions) ? a.period_transactions : [],
          opening_transaction_count: a.opening_transaction_count || (Array.isArray(a.opening_transactions) ? a.opening_transactions.length : 0),
          period_transaction_count: a.period_transaction_count || (Array.isArray(a.period_transactions) ? a.period_transactions.length : 0)
        }));
        const totals = normalized.reduce((acc, a) => {
          acc.opening_debit += a.opening_debit || 0;
          acc.opening_credit += a.opening_credit || 0;
          acc.opening_balance += a.opening_balance || 0;
          acc.period_debit += a.period_debit || 0;
          acc.period_credit += a.period_credit || 0;
          acc.period_balance += a.period_balance || 0;
          acc.ending_debit += a.ending_debit || 0;
          acc.ending_credit += a.ending_credit || 0;
          acc.ending_balance += a.ending_balance || 0;
          return acc;
        }, { opening_debit:0, opening_credit:0, opening_balance:0, period_debit:0, period_credit:0, period_balance:0, ending_debit:0, ending_credit:0, ending_balance:0 });
        return [{
          group_id: 'equity-fallback',
          group_name: 'Equity (By Account Code)',
          group_code: 'EQT',
          ...totals,
          accounts: normalized
        }];
      }
      return [];
    },
    // Fallback builders for P&L when API omits groups
    getIncomeGroups(companyData) {
      // Direct access to income section from companyData
      const income = companyData.income;
      
      if (!income) return [];
      
      if (Array.isArray(income.groups) && income.groups.length) {
        return income.groups;
      }
      
      if (Array.isArray(income.accounts) && income.accounts.length) {
        const normalized = income.accounts.map((a, i) => ({
          account_id: a.account_id || a.account_code || `${a.account_name || 'ACC'}-${i}`,
          account_code: a.account_code,
          account_name: a.account_name,
          account_type: a.account_type,
          opening_debit: a.opening_debit || 0,
          opening_credit: a.opening_credit || 0,
          opening_balance: a.opening_balance || 0,
          period_debit: a.period_debit || 0,
          period_credit: a.period_credit || 0,
          period_balance: a.period_balance || 0,
          ending_debit: a.ending_debit || 0,
          ending_credit: a.ending_credit || 0,
          ending_balance: a.ending_balance || 0,
          opening_transactions: Array.isArray(a.opening_transactions) ? a.opening_transactions : [],
          period_transactions: Array.isArray(a.period_transactions) ? a.period_transactions : [],
          opening_transaction_count: a.opening_transaction_count || (Array.isArray(a.opening_transactions) ? a.opening_transactions.length : 0),
          period_transaction_count: a.period_transaction_count || (Array.isArray(a.period_transactions) ? a.period_transactions.length : 0)
        }));
        const totals = normalized.reduce((acc, a) => {
          acc.opening_debit += a.opening_debit || 0;
          acc.opening_credit += a.opening_credit || 0;
          acc.opening_balance += a.opening_balance || 0;
          acc.period_debit += a.period_debit || 0;
          acc.period_credit += a.period_credit || 0;
          acc.period_balance += a.period_balance || 0;
          acc.ending_debit += a.ending_debit || 0;
          acc.ending_credit += a.ending_credit || 0;
          acc.ending_balance += a.ending_balance || 0;
          return acc;
        }, { opening_debit:0, opening_credit:0, opening_balance:0, period_debit:0, period_credit:0, period_balance:0, ending_debit:0, ending_credit:0, ending_balance:0 });
        const fallbackGroup = [{
          group_id: 'income-fallback',
          group_name: 'Income',
          group_code: 'INC',
          ...totals,
          accounts: normalized
        }];
        return fallbackGroup;
      }
      return [];
    },
    getExpenseGroups(companyData) {
      // Direct access to expense section from companyData
      const expense = companyData.expense;
      
      if (!expense) return [];
      
      if (Array.isArray(expense.groups) && expense.groups.length) {
        return expense.groups;
      }
      
      if (Array.isArray(expense.accounts) && expense.accounts.length) {
        const normalized = expense.accounts.map((a, i) => ({
          account_id: a.account_id || a.account_code || `${a.account_name || 'ACC'}-${i}`,
          account_code: a.account_code,
          account_name: a.account_name,
          account_type: a.account_type,
          opening_debit: a.opening_debit || 0,
          opening_credit: a.opening_credit || 0,
          opening_balance: a.opening_balance || 0,
          period_debit: a.period_debit || 0,
          period_credit: a.period_credit || 0,
          period_balance: a.period_balance || 0,
          ending_debit: a.ending_debit || 0,
          ending_credit: a.ending_credit || 0,
          ending_balance: a.ending_balance || 0,
          opening_transactions: Array.isArray(a.opening_transactions) ? a.opening_transactions : [],
          period_transactions: Array.isArray(a.period_transactions) ? a.period_transactions : [],
          opening_transaction_count: a.opening_transaction_count || (Array.isArray(a.opening_transactions) ? a.opening_transactions.length : 0),
          period_transaction_count: a.period_transaction_count || (Array.isArray(a.period_transactions) ? a.period_transactions.length : 0)
        }));
        const totals = normalized.reduce((acc, a) => {
          acc.opening_debit += a.opening_debit || 0;
          acc.opening_credit += a.opening_credit || 0;
          acc.opening_balance += a.opening_balance || 0;
          acc.period_debit += a.period_debit || 0;
          acc.period_credit += a.period_credit || 0;
          acc.period_balance += a.period_balance || 0;
          acc.ending_debit += a.ending_debit || 0;
          acc.ending_credit += a.ending_credit || 0;
          acc.ending_balance += a.ending_balance || 0;
          return acc;
        }, { opening_debit:0, opening_credit:0, opening_balance:0, period_debit:0, period_credit:0, period_balance:0, ending_debit:0, ending_credit:0, ending_balance:0 });
        return [{
          group_id: 'expense-fallback',
          group_name: 'Expense',
          group_code: 'EXP',
          ...totals,
          accounts: normalized
        }];
      }
      return [];
    },
    resetFilters() {
      this.filters = {
        company_ids: [],
        date_from: '',
        date_to: '',
        elimination_account_codes: [],
        elimination_account_ids: []
      };
      const now = new Date();
      const currentYear = now.getFullYear();
      this.filters.date_from = `${currentYear}-01-01`;
      this.filters.date_to = `${currentYear}-12-31`;
      this.report = null;
      this.error = '';
      this.searchAccount = '';
      this.accountSearchResults = [];
    },
    printReport() {
      window.print();
    },
    generateConsolidatedReport() {
      if (!this.report || !this.report.per_company || !this.report.per_company.length) {
        this.consolidatedReport = null;
        return;
      }

      // Aggregate all groups and accounts from all companies
      this.consolidatedFallback = { income: false, expense: false };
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
      const groupsMap = new Map(); // Keyed by group_name
      let grandTotal = { opening_debit: 0, opening_credit: 0, opening_balance: 0, period_debit: 0, period_credit: 0, period_balance: 0, ending_debit: 0, ending_credit: 0, ending_balance: 0 };

      this.report.per_company.forEach(companyData => {
        const data = companyData.report || companyData;
        const section = data[sectionName];
        if (!section || !section.groups) return;

        section.groups.forEach(group => {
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
      const groupsMap = new Map(); // Keyed by group_name or fallback key
      let usedFallback = false;

      this.report.per_company.forEach(companyData => {
        const data = companyData.report || companyData;
        // income/expense are at the top-level of each company data
        const sec = data[sectionName];
        if (!sec) return;

        if (Array.isArray(sec.groups) && sec.groups.length) {
          sec.groups.forEach(group => {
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
        } else if (Array.isArray(sec.accounts) && sec.accounts.length) {
          usedFallback = true;
          const key = `__FALLBACK_${sectionName.toUpperCase()}__`;
          if (!groupsMap.has(key)) {
            groupsMap.set(key, {
              group_id: `${sectionName}-fallback`,
              group_name: sectionName === 'income' ? 'Income (By Account Code)' : 'Expense (By Account Code)',
              group_code: sectionName === 'income' ? 'INC' : 'EXP',
              opening_debit: 0, opening_credit: 0, opening_balance: 0,
              period_debit: 0, period_credit: 0, period_balance: 0,
              ending_debit: 0, ending_credit: 0, ending_balance: 0,
              accounts: new Map()
            });
          }
          const consolidatedGroup = groupsMap.get(key);
          sec.accounts.forEach(account => {
            // Sum group totals from accounts
            consolidatedGroup.opening_debit += account.opening_debit || 0;
            consolidatedGroup.opening_credit += account.opening_credit || 0;
            consolidatedGroup.opening_balance += account.opening_balance || 0;
            consolidatedGroup.period_debit += account.period_debit || 0;
            consolidatedGroup.period_credit += account.period_credit || 0;
            consolidatedGroup.period_balance += account.period_balance || 0;
            consolidatedGroup.ending_debit += account.ending_debit || 0;
            consolidatedGroup.ending_credit += account.ending_credit || 0;
            consolidatedGroup.ending_balance += account.ending_balance || 0;

            // Transparently aggregate by account_code when no groups
            const accountKey = account.account_code || account.account_name;
            if (!consolidatedGroup.accounts.has(accountKey)) {
              consolidatedGroup.accounts.set(accountKey, {
                account_id: account.account_id || accountKey,
                account_code: account.account_code || accountKey,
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
        }
      });

      const groups = Array.from(groupsMap.values()).map(group => {
        const accounts = Array.from(group.accounts.values()).sort((a, b) => {
          const ac = String(a.account_code || '');
          const bc = String(b.account_code || '');
          return ac.localeCompare(bc);
        });
        return { ...group, accounts };
      });
      if (this.consolidatedFallback && (sectionName === 'income' || sectionName === 'expense')) {
        this.consolidatedFallback[sectionName] = usedFallback;
      }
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
/* Tambahkan styling sesuai kebutuhan */
</style>
