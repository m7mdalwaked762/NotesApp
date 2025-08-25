<script setup>
import  {ref} from 'vue';
const showModal = ref(false);
const newNote = ref('');
const notes = ref([
  
])
function getRandomColor() {
  const letters = '0123456789ABCDEF';    
  let color = '#';
  for (let i = 0; i < 6; i++) {
    color += letters[Math.floor(Math.random() * 16)];
  }
  return color;
}
const addNote = () => {
  notes.value.push({
    id: Math.floor(Math.random() * 1000000),
    text: newNote.value,
    date: new Date(),
    backgroudnColor: getRandomColor()

  })
  showModal.value = false
  newNote.value = ''
}
</script>

<template>
<main>
  <div class="overlay" v-if="showModal">
    <div class="modal">
      <textarea v-model="newNote" id="note" cols="30" rows="10"></textarea>
      <button @click="addNote">Add Note</button>
      <button class="close" @click="showModal = false">Close</button>
    </div>
  </div>
    <div class="container">
        <header>
           
            <h1>Notes</h1>
            <button @click="showModal = true">+</button>
        </header>
        <div class="cards-container">
            <div  v-for="note in notes" :key="note.id" :style="{backgroundColor: note.backgroudnColor}" class="card">
                <p class="main-text"> {{ note.text }}</p>
                <p class="date">{{ note.date.toLocaleDateString() }}</p>
                </div>
        </div>
    </div>
</main>
</template>

<style scoped>
main{
  height: 100vh;
  width: 100vw;
  font-family: sans-serif;
}
.container{
max-width: 1000px;
padding: 10px;
margin:auto ;
}
header{
  display:flex;
  justify-content: space-between;
  align-items: center;
}
h1{
  font-weight: bold;
  margin-bottom: 25px;
  font-size: 75px;
  
}
 header button{
  border: none;
  padding: 10px;
  width: 50px;
  height: 50px;
  cursor: pointer;
  background-color: chocolate;
  border-radius:100% ;

}
.card{
  width: 225px;
  height: 225px;
  background-color: blanchedalmond;
  padding: 10px;
  border-radius: 15px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  margin-right: 20px;
  margin-bottom: 20px;
}
.date{
  font-size: 12px;
  font-weight: bold;
}
.cards-container{
  display: flex;
  flex-wrap: wrap;
}
.overlay{
  position: absolute;
  height: 100%;
  width: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 10;
  display:flex;
  align-items: center;
  justify-content: center;
}
.modal{
  width: 750px;
  background-color: whtie;
  border-radius: 10px;
  padding: 30px;
  position: relative;
  display: flex;
  flex-direction: column;
}
.modal button{
  padding: 10px 20px;
  font-size: 20px;
  width: 100%;
  background-color: darkblue;
  border: none;
  color: white;
  cursor: pointer;
  margin-top: 50px;
}
 .modal .close{
  background-color: red;
  margin-top: 7px;
}
</style>
