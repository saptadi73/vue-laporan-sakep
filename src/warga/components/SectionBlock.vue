<template>
  <div v-if="block" class="bg-white rounded-lg shadow-md overflow-hidden">
    <div :class="['px-6 py-4 text-white', colorClass]">
      <h3 class="text-2xl font-bold uppercase">{{ title }}</h3>
    </div>
    <div class="divide-y divide-gray-300">
      <template v-for="group in block.groups" :key="group.group_id">
        <div :class="[headerBg, 'border-t-2', borderClass]">
          <div @click="$emit('toggle-group', section, group.group_id)" class="px-6 py-4 cursor-pointer hover:opacity-90 transition-colors flex items-center justify-between">
            <div class="flex items-center space-x-3">
              <button class="font-bold text-lg" :class="titleColor">{{ isGroupExpanded(section, group.group_id) ? '▼' : '▶' }}</button>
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
          <transition :css="false" @before-enter="beforeEnter" @enter="enter" @after-enter="afterEnter" @before-leave="beforeLeave" @leave="leave" @after-leave="afterLeave">
          <div v-show="isGroupExpanded(section, group.group_id)" class="px-6 pb-4">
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
                  <tr :class="[totalBg, 'font-bold']">
                    <td class="px-4 py-2 text-gray-900">Ending Balance</td>
                    <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(group.ending_debit) }}</td>
                    <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(group.ending_credit) }}</td>
                    <td class="px-4 py-2 text-right" :class="titleColor">{{ formatCurrency(group.ending_balance) }}</td>
                  </tr>
                </tbody>
              </table>
            </div>

            <div class="mt-4 space-y-3">
              <template v-for="account in group.accounts" :key="account.account_id">
                <div class="bg-gray-50 border border-gray-300 rounded-lg overflow-hidden">
                  <div @click="$emit('toggle-account', section, group.group_id, account.account_id)" class="px-5 py-3 cursor-pointer hover:bg-gray-100 transition-colors flex items-center justify-between">
                    <div class="flex items-center space-x-2">
                      <button class="text-gray-700 font-semibold">{{ isAccountExpanded(section, group.group_id, account.account_id) ? '▼' : '▶' }}</button>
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
                  <transition :css="false" @before-enter="beforeEnter" @enter="enter" @after-enter="afterEnter" @before-leave="beforeLeave" @leave="leave" @after-leave="afterLeave">
                  <div v-show="isAccountExpanded(section, group.group_id, account.account_id)" class="px-5 pb-3 bg-white">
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

                    <div v-if="account.opening_transaction_count > 0" class="mb-3">
                      <div @click="$emit('toggle-transactions', section, group.group_id, account.account_id, 'opening')" class="bg-amber-50 px-3 py-2 border border-amber-200 cursor-pointer hover:bg-amber-100 flex items-center justify-between">
                        <div class="flex items-center space-x-2">
                          <span class="text-amber-800 font-semibold text-xs">{{ isTransactionsExpanded(section, group.group_id, account.account_id, 'opening') ? '▼' : '▶' }}</span>
                          <span class="font-semibold text-amber-900 text-sm">Opening Transactions ({{ account.opening_transaction_count }})</span>
                        </div>
                      </div>
                      <transition :css="false" @before-enter="beforeEnter" @enter="enter" @after-enter="afterEnter" @before-leave="beforeLeave" @leave="leave" @after-leave="afterLeave">
                      <div v-show="isTransactionsExpanded(section, group.group_id, account.account_id, 'opening')" class="border border-amber-200 border-t-0">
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
                            <tr v-for="(trx, idx) in account.opening_transactions" :key="'op-' + idx">
                              <td class="px-2 py-1 text-gray-900">{{ formatDate(trx.date) }}</td>
                              <td class="px-2 py-1 text-gray-900">{{ trx.move_name }}</td>
                              <td class="px-2 py-1 text-gray-700">{{ trx.label }}</td>
                              <td class="px-2 py-1 text-gray-700">{{ trx.partner || '-' }}</td>
                              <td class="px-2 py-1 text-right text-gray-900">{{ formatCurrency(trx.debit) }}</td>
                              <td class="px-2 py-1 text-right text-gray-900">{{ formatCurrency(trx.credit) }}</td>
                              <td class="px-2 py-1 text-right font-semibold" :class="trx.balance >= 0 ? 'text-green-700' : 'text-red-700'">{{ formatCurrency(trx.balance) }}</td>
                            </tr>
                          </tbody>
                        </table>
                      </div>
                      </transition>
                    </div>

                    <div v-if="account.period_transaction_count > 0" class="mb-3">
                      <div @click="$emit('toggle-transactions', section, group.group_id, account.account_id, 'period')" class="bg-green-50 px-3 py-2 border border-green-200 cursor-pointer hover:bg-green-100 flex items-center justify-between">
                        <div class="flex items-center space-x-2">
                          <span class="text-green-800 font-semibold text-xs">{{ isTransactionsExpanded(section, group.group_id, account.account_id, 'period') ? '▼' : '▶' }}</span>
                          <span class="font-semibold text-green-900 text-sm">Period Transactions ({{ account.period_transaction_count }})</span>
                        </div>
                      </div>
                      <transition :css="false" @before-enter="beforeEnter" @enter="enter" @after-enter="afterEnter" @before-leave="beforeLeave" @leave="leave" @after-leave="afterLeave">
                      <div v-show="isTransactionsExpanded(section, group.group_id, account.account_id, 'period')" class="border border-green-200 border-t-0">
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
                            <tr v-for="(trx, idx) in account.period_transactions" :key="'pr-' + idx">
                              <td class="px-2 py-1 text-gray-900">{{ formatDate(trx.date) }}</td>
                              <td class="px-2 py-1 text-gray-900">{{ trx.move_name }}</td>
                              <td class="px-2 py-1 text-gray-700">{{ trx.label }}</td>
                              <td class="px-2 py-1 text-gray-700">{{ trx.partner || '-' }}</td>
                              <td class="px-2 py-1 text-right text-gray-900">{{ formatCurrency(trx.debit) }}</td>
                              <td class="px-2 py-1 text-right text-gray-900">{{ formatCurrency(trx.credit) }}</td>
                              <td class="px-2 py-1 text-right font-semibold" :class="trx.balance >= 0 ? 'text-green-700' : 'text-red-700'">{{ formatCurrency(trx.balance) }}</td>
                            </tr>
                          </tbody>
                        </table>
                      </div>
                      </transition>
                    </div>

                    <div v-if="account.opening_transaction_count === 0 && account.period_transaction_count === 0" class="text-center py-2 text-gray-500 text-sm">Tidak ada transaksi untuk akun ini</div>
                  </div>
                  </transition>
                </div>
              </template>
            </div>
          </div>
          </transition>
        </div>
      </template>
    </div>

    <div :class="[footerBg, 'text-white', 'px-6', 'py-4']">
      <div class="flex justify-between items-center">
        <h4 class="text-xl font-bold uppercase">GRAND TOTAL - {{ title }}</h4>
        <div class="text-right">
          <p class="text-sm">Ending Balance</p>
          <p class="text-2xl font-bold">{{ formatCurrency(block.grand_total.ending_balance) }}</p>
        </div>
      </div>
    </div>

    <div :class="[grandBg, 'px-6', 'py-4']">
      <table class="w-full text-sm">
        <thead class="bg-gray-100 border-b-2 border-gray-300">
          <tr>
            <th class="px-4 py-2 text-left font-bold text-gray-800">Keterangan</th>
            <th class="px-4 py-2 text-right font-bold text-gray-800">Debit</th>
            <th class="px-4 py-2 text-right font-bold text-gray-800">Credit</th>
            <th class="px-4 py-2 text-right font-bold text-gray-800">Balance</th>
          </tr>
        </thead>
        <tbody class="divide-y divide-gray-200 bg-white">
          <tr>
            <td class="px-4 py-2 font-semibold text-gray-800">Opening Balance</td>
            <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(block.grand_total.opening_debit) }}</td>
            <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(block.grand_total.opening_credit) }}</td>
            <td class="px-4 py-2 text-right font-bold text-gray-900">{{ formatCurrency(block.grand_total.opening_balance) }}</td>
          </tr>
          <tr>
            <td class="px-4 py-2 font-semibold text-gray-800">Period Movement</td>
            <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(block.grand_total.period_debit) }}</td>
            <td class="px-4 py-2 text-right text-gray-900">{{ formatCurrency(block.grand_total.period_credit) }}</td>
            <td class="px-4 py-2 text-right font-bold text-gray-900">{{ formatCurrency(block.grand_total.period_balance) }}</td>
          </tr>
          <tr>
            <td class="px-4 py-2 text-gray-900 font-bold">ENDING BALANCE</td>
            <td class="px-4 py-2 text-right text-gray-900 font-bold">{{ formatCurrency(block.grand_total.ending_debit) }}</td>
            <td class="px-4 py-2 text-right text-gray-900 font-bold">{{ formatCurrency(block.grand_total.ending_credit) }}</td>
            <td class="px-4 py-2 text-right" :class="titleColor">{{ formatCurrency(block.grand_total.ending_balance) }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SectionBlock',
  props: ['title','color','section','block','expanded','isGroupExpanded','isAccountExpanded','isTransactionsExpanded','formatCurrency','formatDate'],
  emits: ['toggle-group','toggle-account','toggle-transactions'],
  methods: {
    beforeEnter(el) {
      el.style.height = '0';
      el.style.opacity = '0';
      el.style.overflow = 'hidden';
    },
    enter(el, done) {
      el.style.transition = 'height 0.2s ease, opacity 0.2s ease';
      void el.offsetHeight;
      el.style.height = el.scrollHeight + 'px';
      el.style.opacity = '1';
      const cleanup = (e) => {
        if (e.propertyName === 'height') {
          el.removeEventListener('transitionend', cleanup);
          done();
        }
      };
      el.addEventListener('transitionend', cleanup);
    },
    afterEnter(el) {
      el.style.height = '';
      el.style.transition = '';
      el.style.overflow = '';
    },
    beforeLeave(el) {
      el.style.height = el.scrollHeight + 'px';
      el.style.opacity = '1';
      el.style.overflow = 'hidden';
    },
    leave(el, done) {
      el.style.transition = 'height 0.2s ease, opacity 0.2s ease';
      void el.offsetHeight;
      el.style.height = '0';
      el.style.opacity = '0';
      const cleanup = (e) => {
        if (e.propertyName === 'height') {
          el.removeEventListener('transitionend', cleanup);
          done();
        }
      };
      el.addEventListener('transitionend', cleanup);
    },
    afterLeave(el) {
      el.style.height = '';
      el.style.transition = '';
      el.style.overflow = '';
    }
  },
  computed: {
    colorClass() {
      return { blue: 'bg-blue-900', orange: 'bg-orange-700', green: 'bg-green-800', purple: 'bg-purple-900', pink: 'bg-pink-900' }[this.color] || 'bg-gray-900';
    },
    headerBg() {
      return { blue: 'bg-blue-100', orange: 'bg-orange-100', green: 'bg-green-100', purple: 'bg-purple-100', pink: 'bg-pink-100' }[this.color] || 'bg-gray-100';
    },
    borderClass() {
      return { blue: 'border-blue-300', orange: 'border-orange-300', green: 'border-green-300', purple: 'border-purple-300', pink: 'border-pink-300' }[this.color] || 'border-gray-300';
    },
    totalBg() {
      return { blue: 'bg-blue-50', orange: 'bg-orange-50', green: 'bg-green-50', purple: 'bg-purple-50', pink: 'bg-pink-50' }[this.color] || 'bg-gray-50';
    },
    footerBg() { return this.colorClass; },
    grandBg() {
      return { blue: 'bg-blue-50', orange: 'bg-orange-50', green: 'bg-green-50', purple: 'bg-purple-50', pink: 'bg-pink-50' }[this.color] || 'bg-gray-50';
    },
    titleColor() {
      return { blue: 'text-blue-900', orange: 'text-orange-700', green: 'text-green-800', purple: 'text-purple-900', pink: 'text-pink-900' }[this.color] || 'text-gray-900';
    }
  }
};
</script>
