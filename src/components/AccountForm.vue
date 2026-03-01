<script setup>
//importer ref bch ncreyiw un état réactive (yetbadel)
import { ref } from 'vue'

/**
 defineEmits pour créer l'event  

 lhnee 3ana : add-account 
 */

const emit = defineEmits(['add-account'])

/**
 bch n3lou l'état local mt3 l form
 ref(): bch trod l form yetbadel 
 form.value fiha les données actuelles
 */

const form = ref({
  name: '', // account name
  balance: 0, // solde
  status: 'unknown' //statut par défaut
})
/**
 fonction appelée lors du clic sur "ajouter"
 */
function submit() {
    //vérifier que le nom n'est pas vide
  if (!form.value.name) return

  //envoie les données au parent 
  emit('add-account', { ...form.value })

  //réinitialiser l form
  form.value = {
    name: '',
    balance: 0,
    status: 'unknown'
  }
}
</script>

<template>
  <div class="card">
    <input v-model="form.name" placeholder="Nom du compte" />
    <input v-model.number="form.balance" type="number" placeholder="Solde" />

    <select v-model="form.status">
      <option value="active">active</option>
      <option value="inactive">inactive</option>
      <option value="unknown">unknown</option>
    </select>

    <button @click="submit">Ajouter</button>
  </div>
</template>