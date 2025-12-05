<template>
  <div class="comparison">
    <h1>Сравнить два числа</h1>
    
    <div class="input-group">
      <div class="input-wrapper">
        <label>Первое число:</label>
        <input 
          v-model.number="num1" 
          type="number" 
          placeholder="Введите число"
          class="number-input"
        >
      </div>
      
      <div class="result">
        <div class="symbol" :style="{ color: resultColor }">
          {{ resultSymbol }}
        </div>
        <div class="result-text">{{ resultText }}</div>
      </div>
      
      <div class="input-wrapper">
        <label>Второе число:</label>
        <input 
          v-model.number="num2" 
          type="number" 
          placeholder="Введите число"
          class="number-input"
        >
      </div>
    </div>
    
    <div class="buttons">
      <button @click="compare" class="btn-compare">
        Сравнить
      </button>
      <button @click="clear" class="btn-clear">
        Очистить
      </button>
    </div>
    
    <div v-if="showDetails" class="details">
      <p>{{ num1 }} {{ resultSymbol }} {{ num2 }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CompareNumbers',
  data() {
    return {
      num1: '',
      num2: '',
      resultSymbol: '?',
      resultText: 'Введите числа',
      resultColor: '#666'
    }
  },
  computed: {
    showDetails() {
      return this.resultSymbol !== '?' && 
             this.num1 !== '' && 
             this.num2 !== '';
    }
  },
  methods: {
    compare() {
      // Проверяем, что числа введены
      if (this.num1 === '' || this.num2 === '') {
        this.resultSymbol = '?';
        this.resultText = 'Введите оба числа';
        this.resultColor = '#666';
        return;
      }
      
      // Сравниваем
      if (this.num1 > this.num2) {
        this.resultSymbol = '>';
        this.resultText = 'Первое число больше';
        this.resultColor = '#2ecc71'; // зеленый
      } else if (this.num1 < this.num2) {
        this.resultSymbol = '<';
        this.resultText = 'Первое число меньше';
        this.resultColor = '#e74c3c'; // красный
      } else {
        this.resultSymbol = '=';
        this.resultText = 'Числа равны';
        this.resultColor = '#3498db'; // синий
      }
    },
    
    clear() {
      this.num1 = '';
      this.num2 = '';
      this.resultSymbol = '?';
      this.resultText = 'Введите числа';
      this.resultColor = '#666';
    }
  }
}
</script>

<style scoped>
.comparison {
  background: white;
  border-radius: 10px;
  padding: 30px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  text-align: center;
}

h1 {
  color: #333;
  margin-bottom: 30px;
  font-size: 24px;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-bottom: 25px;
}

.input-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.input-wrapper label {
  margin-bottom: 8px;
  color: #555;
  font-weight: 500;
}

.number-input {
  width: 200px;
  padding: 12px;
  font-size: 16px;
  border: 2px solid #ddd;
  border-radius: 6px;
  text-align: center;
}

.number-input:focus {
  outline: none;
  border-color: #3498db;
}

.result {
  padding: 15px;
}

.symbol {
  font-size: 48px;
  font-weight: bold;
  margin-bottom: 5px;
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.result-text {
  color: #777;
  font-size: 14px;
}

.buttons {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

button {
  flex: 1;
  padding: 12px;
  font-size: 16px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: 500;
}

.btn-compare {
  background: #3498db;
  color: white;
}

.btn-compare:hover {
  background: #2980b9;
}

.btn-clear {
  background: #f1f1f1;
  color: #333;
  border: 1px solid #ddd;
}

.btn-clear:hover {
  background: #e0e0e0;
}

.details {
  background: #f9f9f9;
  padding: 15px;
  border-radius: 6px;
  border-left: 4px solid #3498db;
}

.details p {
  color: #333;
  font-size: 16px;
  font-weight: 500;
}

/* На мобильных */
@media (max-width: 500px) {
  .comparison {
    padding: 20px;
  }
  
  .input-group {
    gap: 15px;
  }
  
  .number-input {
    width: 100%;
  }
  
  .buttons {
    flex-direction: column;
  }
}
</style>