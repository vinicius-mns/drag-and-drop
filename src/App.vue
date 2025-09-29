<script setup lang="ts">
import { reactive, ref } from 'vue'

//x

const tags = [
  '🐦',
  '⛱️',
  '😱',
  '☎️'
]

const inicitalCards = [
  {text: 'my text 1', tags: ['tag0']},
  {text: 'my text 2', tags: ['tag0']},
  {text: 'my text 3', tags: ['tag0']},
  {text: 'my text 4', tags: ['tag0']},
]

const cards = reactive(inicitalCards)

const tagDragged = ref<string>('')

const cardDragged = ref<number | null>(0)

const trashOn = ref(false)

const addTagOnCard = (cardIndex: number, tag: string) => {
  const card = cards[cardIndex]
  if (!card) return
  card.tags.push(tag)
}

const dragTag = (tag: string) => {
  tagDragged.value = tag
}

const dropTag = (cIndex: number) => {
  addTagOnCard(cIndex, tagDragged.value)

  tagDragged.value = ''
}


const dragCard = (i: number) => {
  cardDragged.value = i
  trashOn.value = true
  console.log(i)
}

const removeTagOnCard = () => {
  const tag = tagDragged.value
  const cardIndex = cardDragged.value

  if (cardIndex === null) return

  const card = cards[cardIndex]

  if (!card) return
  
  card.tags = card.tags.filter((t) => t !== tag)
}

const cancelDrag = () => {
  trashOn.value = false
  cardDragged.value = null
}
</script>

<template>
  <div class="page">
    <div class="side" v-if="!trashOn">
      <ul>
        <li v-for="(tag, index) in tags" :key="index" :draggable="true" @dragstart="dragTag(tag)">
          {{ tag }}
        </li>
      </ul>
    </div>

    <div class="trash-side" v-else @dragover.prevent @drop="removeTagOnCard()">

    </div>
  
    <main class="main">
      <div 
        class="card"
        v-for="(card, i) in cards"
        :key="i" 
        @dragover.prevent
        @drop="() => dropTag(i)"
        @dragstart="dragCard(i)"
      >
        <p>{{ card.text }}</p>

        <ul>
          <li v-for="(tag, i) in card.tags" :key="i" :draggable="true" @dragstart="dragTag(tag)" @dragend="cancelDrag">
            {{ tag }}
          </li>
        </ul>
      </div>
    </main>
  </div>
</template>

<style scoped lang="scss">
.page {
  display: flex;

  & .side {
    width: 600px;
    height: 100dvh;
    background-color: red;

    & li {
      background-color: rgb(89, 230, 255);
      width: 50px;
      aspect-ratio: 1;
      border-radius: 50%;
      text-align: center;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 8px;
      font-size: 25px;
      text-shadow: black 2px 2px 2px;
      
      cursor: grab;
      transform: translate(0, 0); // remove a cor do elemento pai de fundo
    }
  }

  & .trash-side {
    width: 600px;
    height: 100dvh;
    background-color: green;
  }
  
  & .main {
    background-color: black;
    width: 100%;
    height: 100dvh;

    & .card {
      background-color: white;
      width: 400px;
      border-radius: 20px;
      margin: 20px;
      padding: 20px;
      box-sizing: border-box;

      & ul {
        display: flex;
        flex-wrap: wrap;
      }

      & li {
        background-color: rgb(89, 230, 255);
        text-decoration: none;
        list-style: none;
        width: auto;
        padding: 10px;
        border-radius: 10px;
        margin: 8px 8px 0 0;
      }
    }
  }
}
</style>
