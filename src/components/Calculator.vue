<template>
  <div class="calculator">
    <div class="display">
      <div class="expression">{{ expression || '0' }}</div>
      <div class="result">{{ result }}</div>
    </div>
    <div class="buttons">
      <!-- Row 1 -->
      <button class="btn func" @click="clear">AC</button>
      <button class="btn func" @click="toggleSign">+/-</button>
      <button class="btn func" @click="append('%')">%</button>
      <button class="btn operator" @click="append('/')">÷</button>
      <!-- Row 2 -->
      <button class="btn" @click="append('7')">7</button>
      <button class="btn" @click="append('8')">8</button>
      <button class="btn" @click="append('9')">9</button>
      <button class="btn operator" @click="append('*')">×</button>
      <!-- Row 3 -->
      <button class="btn" @click="append('4')">4</button>
      <button class="btn" @click="append('5')">5</button>
      <button class="btn" @click="append('6')">6</button>
      <button class="btn operator" @click="append('-')">−</button>
      <!-- Row 4 -->
      <button class="btn" @click="append('1')">1</button>
      <button class="btn" @click="append('2')">2</button>
      <button class="btn" @click="append('3')">3</button>
      <button class="btn operator" @click="append('+')">+</button>
      <!-- Row 5 -->
      <button class="btn zero" @click="append('0')">0</button>
      <button class="btn" @click="append('.')">.</button>
      <button class="btn operator" @click="calculate">=</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CalculatorApp',
  data() {
    return {
      expression: '',
      result: ''
    }
  },
  methods: {
    append(value) {
      const operators = ['+', '-', '*', '/'];
      const lastChar = this.expression.slice(-1);
      if (operators.includes(value) && operators.includes(lastChar)) {
        this.expression = this.expression.slice(0, -1);
      }
      this.expression += value;
      this.previewResult();
    },
    clear() {
      this.expression = '';
      this.result = '';
    },
    toggleSign() {
      if (!this.expression) return;
      if (this.expression.startsWith('-')) {
        this.expression = this.expression.slice(1);
      } else {
        this.expression = '-' + this.expression;
      }
    },
    previewResult() {
      try {
        const preview = Function('"use strict"; return (' + this.expression + ')')();
        if (isFinite(preview)) {
          this.result = '= ' + parseFloat(preview.toFixed(10));
        }
      } catch {
        this.result = '';
      }
    },
    calculate() {
      try {
        const answer = Function('"use strict"; return (' + this.expression + ')')();
        if (!isFinite(answer)) {
          this.result = 'Error';
          return;
        }
        this.expression = String(parseFloat(answer.toFixed(10)));
        this.result = '';
      } catch {
        this.result = 'Error';
      }
    }
  }
}
</script>

<style scoped>
.calculator {
  background: #1c1c1e;
  border-radius: 24px;
  padding: 24px 20px 20px;
  width: min(340px, 92vw);
  box-shadow: 0 24px 80px rgba(0, 0, 0, 0.6);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  overflow: hidden;
}

.display {
  text-align: right;
  padding: 0 8px 24px;
  min-height: 90px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.expression {
  color: #ffffff;
  font-size: 2.4rem;
  font-weight: 300;
  word-break: break-all;
  line-height: 1.2;
}

.result {
  color: #888;
  font-size: 1.1rem;
  min-height: 1.4rem;
  margin-top: 4px;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
}

.btn {
  background: #3a3a3c;
  color: #ffffff;
  border: none;
  border-radius: 50%;
  width: 100%;
  aspect-ratio: 1;
  font-size: 1.4rem;
  font-weight: 400;
  cursor: pointer;
  transition: filter 0.1s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn:active {
  filter: brightness(1.4);
}

.btn.func {
  background: #636366;
  color: #ffffff;
}

.btn.operator {
  background: #ff9f0a;
  color: #ffffff;
}

/* 0 button spans 2 columns, pill shaped */
.btn.zero {
  grid-column: span 2;
  border-radius: 36px;
  width: 100%;
  aspect-ratio: unset;
  height: 100%;
  justify-content: flex-start;
  padding-left: 26px;
}
</style>
