<script setup>
/**
 * definePropos permet de déclarer les data reçues du parent (aacountlist)
 * on reçoit: account 
 */
const props = defineProps({
  account: Object
})
/**
 * defineEmits déclare les events que ce composant 
 * peut envoyer vers le parent
 */
const emit = defineEmits(['delete-account', 'update-status'])
/**
 * fonction bch nbadlou status du compte
 * on envoi une demande au parent avec :
 - id du compte
 - nouveau statut 
 */
function changeStatus(status) {
  emit('update-status', {
    id: props.account.id,
    status
  })
}
</script>

<template>
  <div class="account-card" :class="account.status">
    <h3>{{ account.name }}</h3>
    <p>Solde : {{ account.balance }}€</p>
    <p>Statut : {{ account.status }}</p>

    <div class="buttons">
      <button @click="changeStatus('active')">Active</button>
      <button @click="changeStatus('inactive')">Inactive</button>
      <button @click="changeStatus('unknown')">Unknown</button>
      <button @click="emit('delete-account', account.id)">Delete</button>
    </div>
  </div>
</template>