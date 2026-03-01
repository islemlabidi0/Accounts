<script setup>
import { ref, computed } from 'vue'
import AccountForm from './components/AccountForm.vue'
import AccountList from './components/AccountList.vue'

const accounts = ref([])

function addAccount(account) {
  accounts.value.push({
    id: Date.now(),
    ...account
  })
}

function deleteAccount(id) {
  accounts.value = accounts.value.filter(acc => acc.id !== id)
}

function updateStatus({ id, status }) {
  const account = accounts.value.find(acc => acc.id === id)
  if (account) account.status = status
}

const totalActive = computed(() =>
  accounts.value
    .filter(acc => acc.status === 'active')
    .reduce((sum, acc) => sum + Number(acc.balance), 0)
)

const totalInactive = computed(() =>
  accounts.value
    .filter(acc => acc.status === 'inactive')
    .reduce((sum, acc) => sum + Number(acc.balance), 0)
)
</script>

<template>
  <div class="container">
    <AccountForm @add-account="addAccount" />

    <div class="totals">
      <p>Total actifs : {{ totalActive }}€</p>
      <p>Total inactifs : {{ totalInactive }}€</p>
    </div>

    <AccountList
      :accounts="accounts"
      @delete-account="deleteAccount"
      @update-status="updateStatus"
    />
  </div>
</template>