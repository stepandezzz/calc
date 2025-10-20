<template>
  <div class="calculator">
    <div class="display">{{ displayValue }}</div>
    <div class="buttons">
      <button @click="clear" class="btn">C</button>
      <button @click="appendNumber('7')" class="btn">7</button>
      <button @click="appendNumber('8')" class="btn">8</button>
      <button @click="appendNumber('9')" class="btn">9</button>
      
      <button @click="setOperation('+')" class="btn">+</button>
      <button @click="appendNumber('4')" class="btn">4</button>
      <button @click="appendNumber('5')" class="btn">5</button>
      <button @click="appendNumber('6')" class="btn">6</button>
      
      <button @click="setOperation('-')" class="btn">-</button>
     <button @click="appendNumber('1')" class="btn">1</button>
      <button @click="appendNumber('2')" class="btn">2</button>
      <button @click="appendNumber('3')" class="btn">3</button>
      
      
      
      
      <button @click="calculate" class="btn equals">=</button>
      <button @click="setOperation('×')" class="btn">×</button>
      <button @click="setOperation('/')" class="btn">/</button>
      <button @click="appendNumber('0')" class="btn">0</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Calculator',
  data() {
    return {
      displayValue: '0',
      firstOperand: null,
      operator: null,
      waitingForSecondOperand: false
    }
  },
  methods: {
    appendNumber(number) {
      if (this.waitingForSecondOperand) {
        this.displayValue = number
        this.waitingForSecondOperand = false
      } else {
        this.displayValue = this.displayValue === '0' ? number : this.displayValue + number
      }
    },
    
    setOperation(nextOperator) {
      const inputValue = parseFloat(this.displayValue)
      
      if (this.firstOperand === null) {
        this.firstOperand = inputValue
      } else if (this.operator) {
        const result = this.performCalculation()
        this.displayValue = `${result}`
        this.firstOperand = result
      }
      
      this.operator = nextOperator
      this.waitingForSecondOperand = true
    },
    
    performCalculation() {
      const first = this.firstOperand
      const second = parseFloat(this.displayValue)
      
      if (this.operator === '+') return first + second
      if (this.operator === '-') return first - second
      if (this.operator === '*') return first * second
      if (this.operator === '/') {
        if (second === 0) {
          alert('Ошибка: деление на ноль!')
          return 0
        }
        return first / second
      }
      
      return second
    },
    
    calculate() {
      if (this.operator && !this.waitingForSecondOperand) {
        const result = this.performCalculation()
        this.displayValue = `${result}`
        this.firstOperand = result
        this.operator = null
        this.waitingForSecondOperand = false
      }
    },
    
    clear() {
      this.displayValue = '0'
      this.firstOperand = null
      this.operator = null
      this.waitingForSecondOperand = false
    }
  }
}
</script>

<style scoped>
.calculator {
  max-width: 300px;
  margin: 0 auto;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 5px;
  font-family: Arial, sans-serif;
  background-color: white;
}

.display {
  height: 60px;
  padding: 10px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 3px;
  font-size: 24px;
  text-align: right;
  line-height: 60px;
  background-color: #f9f9f9;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
}

.btn {
  height: 60px;
  border: 1px solid #ccc;
  border-radius: 3px;
  background-color: white;
  font-size: 18px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn:hover {
  background-color: #f0f0f0;
}

.btn:active {
  background-color: #e0e0e0;
}

.equals {
  grid-column: span 1;
}
</style>