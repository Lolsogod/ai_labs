<script setup>
import {onMounted, reactive, ref} from 'vue'

const STORAGE_KEY = 'animal_tree_db'

function loadTree() {
  const data = localStorage.getItem(STORAGE_KEY)
  if (!data) {
    return {
      question: 'Большое?',
      yes: {
        question: 'Плавает?',
        yes: { question: 'Кит?', yes: null, no: null },
        no: { question: 'Слон?', yes: null, no: null }
      },
      no: { question: 'Мышь?', yes: null, no: null }
    }
  }
  return JSON.parse(data)
}

function saveTree(tree) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(tree))
}

const tree = reactive(loadTree())

const currentNode = ref(null)
const parentNode = ref(null)
const lastAnswer = ref(null)

const mode = ref('question')

const newAnimal = ref('')
const newQuestion = ref('')

function startGame() {
  newAnimal.value = ''
  newQuestion.value = ''
  currentNode.value = tree
  parentNode.value = null
  lastAnswer.value = null
  mode.value = 'question'
}

function answerYes() {
  step('yes')
}

function answerNo() {
  step('no')
}

function step(answer) {
  if (!currentNode.value) return

  if (!currentNode.value.yes && !currentNode.value.no) {
    if (answer === 'yes') {
      alert('Угадал! Это -  ' + currentNode.value.question.replace(/\?$/, '.'))
      startGame()
      return
    }

    mode.value = 'giveup'
    lastAnswer.value = answer
    return
  }

  parentNode.value = currentNode.value
  lastAnswer.value = answer
  currentNode.value = currentNode.value[answer]

  if (!currentNode.value) {
    mode.value = 'giveup'
  }
}

function saveNewAnimal() {
  if (!newAnimal.value.trim()) return
  mode.value = 'difference'
}

function applyLearning() {
  if (!newQuestion.value.trim()) return

  const newNode = {
    question: newQuestion.value + '?',
    yes: null,
    no: null
  }

  newNode.yes = {question: newAnimal.value + '?', yes: null, no: null}
  newNode.no = currentNode.value

  if (!parentNode.value) {
    Object.assign(tree, newNode)
  } else {
    parentNode.value[lastAnswer.value] = newNode
  }

  saveTree(tree)
  alert('Система обучилась!')
  startGame()
}

onMounted(startGame)
</script>

<template>
  <div class="p-4 space-y-4 text-base">
    <div v-if="mode === 'question'">
      <h2 class="mb-2">{{ currentNode?.question }}</h2>
      <button class="px-3 py-1 bg-green-300 rounded mr-2" @click="answerYes">Да</button>
      <button class="px-3 py-1 bg-red-300 rounded" @click="answerNo">Нет</button>
    </div>

    <div v-else-if="mode === 'giveup'">
      <p>Я сдаюсь. Какое животное вы загадали?</p>
      <input v-model="newAnimal" class="border p-1"  />
      <button class="ml-2 px-3 py-1 bg-blue-300 rounded" @click="saveNewAnimal">Далее</button>
    </div>

    <div v-else-if="mode === 'difference'">
      <p>Чем {{ newAnimal }} отличается от моего варианта {{ currentNode?.question }}</p>
      <input v-model="newQuestion" class="border p-1"/>
      <button class="ml-2 px-3 py-1 bg-blue-300 rounded" @click="applyLearning">Сохранить</button>
    </div>

    <button class="px-3 py-1 bg-gray-200 rounded" @click="startGame">Начать заново</button>
  </div>
</template>

<style scoped>
</style>
