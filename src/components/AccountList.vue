<script setup>
import AccountCard from './AccountCard.vue'

/**
 * defineProps déclari les données reçues du parent (App.vue)
 * lhnee on reçoit : accounts: un tableau de comptes
 */
defineProps({
  accounts: Array
})
/**
 * defineEmits ndeclariw les events eli houme hnee 
 * delete account and update status
 */
const emit = defineEmits(['delete-account', 'update-status'])
</script>

<template>
  <div>
    <!--
        v-for bch nparcouriw le tableau accounts

        w fi kol account n3mlou composant AccountCard 
    -->
    <AccountCard
      v-for="account in accounts"
      :key="account.id"
      :account="account"
      @delete-account="emit('delete-account', $event)"
      @update-status="emit('update-status', $event)"
    />
  </div>
</template>