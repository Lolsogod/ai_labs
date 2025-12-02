<script setup>
import { reactive, ref } from 'vue'

const expr = ref('A & B | (C ^ D)')
const parsed = ref(false)
const rpn = ref([])
const error = ref('')
const finalResult = ref(null)
const vars = reactive({})

function tokenize(input) {
  const normalized = input
      .replace(/\bAND\b/ig, '&')
      .replace(/\bOR\b/ig, '|')
      .replace(/\bXOR\b/ig, '^')
      .replace(/\bNOT\b/ig, '!')
      .replace(/\s+/g, '')

  const tokens = []
  let i = 0

  while (i < normalized.length) {
    const ch = normalized[i]

    if (['(', ')', '!', '&', '|', '^'].includes(ch)) {
      tokens.push(ch)
      i++
      continue
    }

    if (/[A-Za-z0-9_]/.test(ch)) {
      let j = i, name = ''
      while (j < normalized.length && /[A-Za-z0-9_]/.test(normalized[j])) {
        name += normalized[j]
        j++
      }
      tokens.push(name)
      i = j
      continue
    }

    throw new Error('Недопустимый символ: ' + ch)
  }

  return tokens
}

const OPS = {
  '!': { prec: 4, assoc: 'right', arity: 1 },
  '&': { prec: 3, assoc: 'left', arity: 2 },
  '^': { prec: 2, assoc: 'left', arity: 2 },
  '|': { prec: 1, assoc: 'left', arity: 2 }
}

function isOperator(t) {
  return OPS[t] !== undefined
}
function isVariable(t) {
  return !isOperator(t) && t !== '(' && t !== ')'
}

function infixToRPN(tokens) {
  const out = []
  const stack = []

  for (const t of tokens) {
    if (isVariable(t)) {
      out.push(t)
      continue
    }

    if (isOperator(t)) {
      while (stack.length) {
        const top = stack[stack.length - 1]
        if (!isOperator(top)) break
        const o1 = t, o2 = top
        if ((OPS[o1].assoc === 'left' && OPS[o1].prec <= OPS[o2].prec) ||
            (OPS[o1].assoc === 'right' && OPS[o1].prec < OPS[o2].prec)) {
          out.push(stack.pop())
          continue
        }
        break
      }
      stack.push(t)
      continue
    }

    if (t === '(') {
      stack.push(t)
      continue
    }

    if (t === ')') {
      let found = false
      while (stack.length) {
        const top = stack.pop()
        if (top === '(') { found = true; break }
        out.push(top)
      }
      if (!found) throw new Error('Несбалансированные скобки')

    }
  }

  while (stack.length) {
    const top = stack.pop()
    if (top === '(') throw new Error('Несбалансированные скобки')
    out.push(top)
  }

  return out
}

function evalRPN(rpnTokens, values) {
  const st = []

  for (const t of rpnTokens) {
    if (isVariable(t)) {
      st.push(Boolean(values[t]))
      continue
    }
    if (isOperator(t)) {
      const op = OPS[t]
      if (op.arity === 1) {
        const a = st.pop()
        st.push(!a)
      } else {
        const b = st.pop()
        const a = st.pop()
        let r = null
        if (t === '&') r = a && b
        if (t === '|') r = a || b
        if (t === '^') r = a !== b
        st.push(r)
      }
      continue
    }
  }

  if (st.length !== 1) throw new Error('Ошибка вычисления')
  return st[0]
}

function parseExpr() {
  error.value = ''
  finalResult.value = null
  parsed.value = false
  rpn.value = []

  let tokens
  try {
    tokens = tokenize(expr.value)
  } catch (e) {
    error.value = e.message
    return
  }

  const unique = [...new Set(tokens.filter(isVariable))]
  unique.forEach(v => { if (!(v in vars)) vars[v] = false })

  try {
    rpn.value = infixToRPN(tokens)
    parsed.value = true
  } catch (e) {
    error.value = e.message
  }
}

function evaluateExpr() {
  error.value = ''
  try {
    finalResult.value = evalRPN(rpn.value, vars)
  } catch (e) {
    error.value = e.message
  }
}

function resetAll() {
  expr.value = ''
  rpn.value = []
  parsed.value = false
  finalResult.value = null
  error.value = ''
  for (const k in vars) delete vars[k]
}
</script>

<template>
  <div class="lab2">
    <div>
      <input
          v-model="expr"
          :disabled="parsed"
          placeholder="A & B | (C ^ D)"
      />
    </div>

    <div class="btns">
      <button @click="resetAll">Сброс</button>
      <button @click="parseExpr" :disabled="parsed">Продолжить</button>
    </div>

    <div v-if="error" class="err">{{ error }}</div>

    <!-- variables -->
    <div v-if="parsed" class="vars">
      <h3>Значения переменных</h3>
      <div v-for="(v, name) in vars" :key="name" class="var-row">
        <label>{{ name }}:</label>
        <select v-model="vars[name]">
          <option :value="true">True</option>
          <option :value="false">False</option>
        </select>
      </div>

      <button class="eval-btn" @click="evaluateExpr">Вычислить</button>
    </div>

    <div v-if="finalResult !== null" class="result">
      Результат: <b>{{ finalResult ? 'True' : 'False' }}</b>
    </div>
  </div>
</template>