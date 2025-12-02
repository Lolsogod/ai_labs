<script setup>
import { ref } from 'vue'

const expr = ref('(A or (not A)) and B')
const simplified = ref('')
const error = ref('')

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

    if (["(", ")", "!", "&", "|", "^"].includes(ch)) {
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

function isOperator(t) { return OPS[t] !== undefined }
function isVariable(t) { return !isOperator(t) && t !== '(' && t !== ')' }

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

    if (t === '(') { stack.push(t); continue }
    if (t === ')') {
      let ok = false
      while (stack.length) {
        const top = stack.pop()
        if (top === '(') { ok = true; break }
        out.push(top)
      }
      if (!ok) throw new Error('Скобки несбалансированы')
      continue
    }
  }

  while (stack.length) {
    const top = stack.pop()
    if (top === '(') throw new Error('Скобки несбалансированы')
    out.push(top)
  }

  return out
}

function rpnToAST(rpn) {
  const st = []

  for (const t of rpn) {
    if (isVariable(t)) {
      st.push({ type: 'var', name: t })
      continue
    }
    if (isOperator(t)) {
      const op = OPS[t]
      if (op.arity === 1) {
        const a = st.pop()
        st.push({ type: 'unary', op: t, a })
      } else {
        const b = st.pop(), a = st.pop()
        st.push({ type: 'bin', op: t, a, b })
      }
    }
  }

  if (st.length !== 1) throw new Error('Ошибка построения AST')
  return st[0]
}

function simplify(node) {
  if (node.type === 'var') return node

  if (node.type === 'unary') {
    const a = simplify(node.a)

    if (a.type === 'unary' && a.op === '!') return simplify(a.a)

    return { type: 'unary', op: '!', a }
  }

  if (node.type === 'bin') {
    const a = simplify(node.a)
    const b = simplify(node.b)
    const op = node.op

    if (op === '&' && isSame(a, b)) return a
    if (op === '|' && isSame(a, b)) return a

    if (op === '|' && isConst(a, true)) return { type: 'const', val: true }
    if (op === '|' && isConst(b, true)) return { type: 'const', val: true }
    if (op === '&' && isConst(a, false)) return { type: 'const', val: false }
    if (op === '&' && isConst(b, false)) return { type: 'const', val: false }

    if (op === '&' && isConst(a, true)) return b
    if (op === '&' && isConst(b, true)) return a
    if (op === '|' && isConst(a, false)) return b
    if (op === '|' && isConst(b, false)) return a

    if (isNegationPair(a, b)) {
      return { type: 'const', val: op === '|' }
    }
    if (isNegationPair(b, a)) {
      return { type: 'const', val: op === '|' }
    }

    return { type: 'bin', op, a, b }
  }

  return node
}

function isConst(n, v) {
  return n.type === 'const' && n.val === v
}

function isSame(a, b) {
  if (a.type !== b.type) return false
  if (a.type === 'var') return a.name === b.name
  if (a.type === 'const') return a.val === b.val
  return false
}

function isNegationPair(a, b) {
  return b.type === 'unary' && b.op === '!' && isSame(a, b.a)
}

function astToString(n) {
  if (n.type === 'var') return n.name
  if (n.type === 'const') return n.val ? 'True' : 'False'
  if (n.type === 'unary') return '!' + wrap(n.a)
  if (n.type === 'bin') return wrap(n.a) + ' ' + n.op + ' ' + wrap(n.b)
}

function wrap(n) {
  if (n.type === 'var' || n.type === 'const') return astToString(n)
  return '(' + astToString(n) + ')'
}

function simplifyExpr() {
  error.value = ''
  simplified.value = ''

  let tokens
  try {
    tokens = tokenize(expr.value)
  } catch (e) {
    error.value = e.message
    return
  }

  let rpn
  try {
    rpn = infixToRPN(tokens)
  } catch (e) {
    error.value = e.message
    return
  }

  let ast
  try {
    ast = rpnToAST(rpn)
  } catch (e) {
    error.value = e.message
    return
  }

  const simp = simplify(ast)
  simplified.value = astToString(simp)
}

function resetAll() {
  expr.value = ''
  simplified.value = ''
  error.value = ''
}
</script>

<template>
  <div class="lab3">
    <input v-model="expr" placeholder="(A or (not A)) and B" />

    <div class="btns">
      <button @click="resetAll">Сброс</button>
      <button @click="simplifyExpr">Упростить</button>
    </div>

    <div v-if="error" class="err">{{ error }}</div>

    <div v-if="simplified" class="res">
      Упрощённое выражение: <b>{{ simplified }}</b>
    </div>
  </div>
</template>