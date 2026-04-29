<script setup>
import { ref } from 'vue';

const showForm = ref(false);

const newMemo = ref("");

const memos = ref([]);

const errorMessage = ref("");

function addMemo() {
  if (!newMemo.value) {
    errorMessage.value = "Memo harus diisi";
    return;
  }

  memos.value.push(
    {
      "id": Date.now(),
      "memo": newMemo.value,
      "date_created": new Date().toLocaleDateString("en-GB"),
      "background_color": getRandomColor()
    }
  );

  newMemo.value = "";
  errorMessage.value = "";
  showForm.value = false;
}

function removeMemo(id) {
  memos.value = memos.value.filter((memo) => memo.id !== id);
}

function getRandomColor() {
  return `#${Math.floor(Math.random() * 16777215).toString(16)}`;
}

</script>

<template>
  <main>
    <header class="header">
      <div class="container header-content">
        <h1 class="header-title">Memo List</h1>
        <button @click="showForm = true" class="header-button">+ Buat</button>
      </div>
    </header>
    <div class="container">
      <div class="main-content">
        <div v-for="item in memos" class="card card-body" :style="{ backgroundColor: item.background_color }"
          :key="item.id">
          <p class="card-content">{{ item.memo }}</p>
          <div class="card-footer">
            <p class="card-date">{{ item.date_created }}</p>
            <button @click="removeMemo(item.id)" class="btn-delete">Hapus</button>
          </div>
        </div>
      </div>
    </div>
    <footer class="footer">
      <p class="text-">Created by: Matius Rimbe</p>
    </footer>

    <div v-if="showForm" class="overlay">
      <div class="modal-container">
        <div class="modal-card">
          <div class="modal-card-header">
            <h3 class="modal-title">Buat Memo</h3>
            <button @click="showForm = false" class="btn-close">&times;</button>
          </div>
          <div class="error-container">
            <p v-if="errorMessage" class="error-message">{{ errorMessage }}</p>
          </div>
          <div class="modal-card-body">
            <textarea v-model="newMemo" name="memo" id="memo" rows="5" placeholder="Tuliskan apapun disini ..."
              class="modal-textarea"></textarea>
            <button @click="addMemo" class="btn-save">Simpan</button>
          </div>
        </div>
      </div>
    </div>

  </main>
</template>

<style scoped>
main {
  display: flex;
  justify-content: center;
  position: relative;
}

.container {
  max-width: 900px;
  width: 100%;
}

.header {
  background-color: #c2c2c2;
  display: flex;
  justify-content: center;
  position: fixed;
  left: 0;
  top: 0;
  width: 100%;
}

.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 15px;
}

.header-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-title {
  color: #1d1d1d;
  font-size: 28px;
}

.header-button {
  padding: 10px 20px;
  border: none;
  border-radius: 20px;
  font-weight: 500;
  font-size: 18px;
  color: white;
  cursor: pointer;
  background-color: #2c2c2c;
}

.header-button:hover {
  background-color: #1d1d1d;
}

.main-content {
  background-color: #fff;
  border-radius: 10px;
  margin: 120px 0 100px 0;
  padding: 40px 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  gap: 2rem;
  flex-wrap: wrap;
}

.card {
  height: 255px;
  width: 255px;
  border-radius: 20px;
}

.card-body {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 20px;
}

.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.btn-delete {
  padding: 5px 10px;
  border: none;
  cursor: pointer;
  border-radius: 10px;
  background-color: #ca3838;
  color: #fff;
}

.btn-delete:hover {
  background-color: #a72424;
  color: #fff;
}

.footer {
  background-color: #c2c2c2;
  padding: 15px;
  display: flex;
  justify-content: center;
  position: absolute;
  left: 0;
  bottom: 0px;
  width: 100%;
}

.footer p {
  font-size: 18px;
}

.overlay {
  position: absolute;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  background-color: rgb(0, 0, 0, 0.85);
}

.modal-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.modal-card {
  background-color: #fff;
  display: flex;
  flex-direction: column;
  gap: 20px;
  max-width: 500px;
  width: 100%;
  justify-content: center;
  border-radius: 10px;
  overflow: hidden;
  padding-bottom: 20px;
}

.modal-card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px;
  background-color: #c2c2c2;
}

.btn-close {
  border: none;
  padding: 5px 10px;
  border-radius: 5px;
  font-weight: bold;
  font-size: 18px;
  cursor: pointer;
  background: none;
}

.btn-close:hover {
  background-color: #1d1d1d;
  color: #fff;
}

.modal-card-body {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  padding: 0 20px;
}

.btn-save {
  padding: 10px 20px;
  border: none;
  border-radius: 10px;
  width: fit-content;
  font-size: 18px;
  color: white;
  cursor: pointer;
  background-color: #2c2c2c;
}

.btn-save:hover {
  background-color: #1d1d1d
}

.modal-textarea {
  width: 100%;
  border: 1px solid #c2c2c2;
  border-radius: 10px;
  padding: 20px;
  font-size: 18px;
}

.modal-title {
  font-size: 20px;
  color: #1d1d1d;
}

.error-container {
  background-color: #ffacac;
  margin: 0 20px;
  border-radius: 10px;
}

.error-message {
  color: #ca3838;
  padding: 20px;
  text-align: center;
}
</style>
