<template>
  <div class="converter">
    <h1>💰 Currency Converter</h1>

    <div class="inputs">
      <input v-model.number="amount" type="number" min="0" />
      
      <select v-model="fromCurrency">
        <option value="USD">USD</option>
        <option value="INR">INR</option>
        <option value="EUR">EUR</option>
      </select>

      <span>to</span>

      <select v-model="toCurrency">
        <option value="USD">USD</option>
        <option value="INR">INR</option>
        <option value="EUR">EUR</option>
      </select>

      <button @click="convertCurrency">Convert</button>
    </div>

    <div v-if="convertedAmount !== null" class="result">
      <h2>{{ amount }} {{ fromCurrency }} = {{ convertedAmount }} {{ toCurrency }}</h2>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CurrencyConverter',
  data() {
    return {
      amount: 1,
      fromCurrency: 'USD',
      toCurrency: 'INR',
      convertedAmount: null,
      conversionRates: {
        USD: { INR: 83.2, EUR: 0.91, USD: 1 },
        INR: { USD: 0.012, EUR: 0.011, INR: 1 },
        EUR: { USD: 1.1, INR: 91.5, EUR: 1 },
      },
    };
  },
  methods: {
    convertCurrency() {
      const rate = this.conversionRates[this.fromCurrency][this.toCurrency];
      this.convertedAmount = (this.amount * rate).toFixed(2);
    },
  },
};
</script>

<style scoped>
.converter {
  background: white;
  padding: 30px;
  max-width: 400px;
  margin: 40px auto;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

.inputs {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 20px;
}

input, select, button {
  padding: 8px;
  font-size: 16px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

button {
  background: #007bff;
  color: white;
  border: none;
  cursor: pointer;
  transition: 0.2s;
}

button:hover {
  background: #0056b3;
}

.result {
  margin-top: 20px;
  color: #2c3e50;
}
</style>