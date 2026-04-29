<template>
  <div class="container">
    <h2>📝 Mes Tâches</h2>

    <div class="input-group">
      <input v-model="tache" placeholder="Ajouter une tâche..." />
      <button @click="ajouter">Ajouter</button>
    </div>

    <button v-if="liste.length > 0" class="delete-all" @click="supprimerTous">
      Supprimer tous
    </button>

    <ul>
      <li v-for="(t, i) in liste" :key="i">
        <span>{{ t }}</span>
        <button class="delete" @click="supprimer(i)">✖</button>
      </li>
    </ul>

    <p v-if="liste.length === 0" class="empty">Aucune tâche.</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      tache: '',
      liste: []
    }
  },
  methods: {
    ajouter() {
      if (this.tache.trim() === '') return
      this.liste.push(this.tache)
      this.tache = ''
    },
    supprimer(i) {
      this.liste.splice(i, 1)
    },
    supprimerTous() {
      this.liste = []
    }
  }
}
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 50px auto;
  padding: 20px;
  border-radius: 10px;
  background: #f5f7fa;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
  text-align: center;
}

h2 {
  margin-bottom: 20px;
}

.input-group {
  display: flex;
  gap: 10px;
}

input {
  flex: 1;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

button {
  padding: 8px 12px;
  border: none;
  background: #3498db;
  color: white;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background: #2980b9;
}

.delete {
  background: #e74c3c;
}

.delete:hover {
  background: #c0392b;
}

.delete-all {
  margin-top: 10px;
  background: #e67e22;
}

ul {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

li {
  display: flex;
  justify-content: space-between;
  background: white;
  padding: 8px;
  margin-bottom: 8px;
  border-radius: 5px;
}

.empty {
  color: #888;
  margin-top: 15px;
}
</style>