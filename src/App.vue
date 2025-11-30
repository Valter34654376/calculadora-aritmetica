<template>
  <div class="calculator">
    <h1>Calculadora Aritmética</h1>
    
    <!-- Inputs para os números -->
    <input type="number" v-model.number="num1" placeholder="Digite o primeiro número" />
    <input type="number" v-model.number="num2" placeholder="Digite o segundo número" />

    <!-- Select para operação -->
    <select v-model="operation">
      <option value="+">Soma (+)</option>
      <option value="-">Subtração (-)</option>
      <option value="*">Multiplicação (*)</option>
      <option value="/">Divisão (/)</option>
    </select>

    <!-- Resultado -->
    <h2>Resultado: {{ result }}</h2>
  </div>
</template>

<script>
export default {
  data() {
    return {
      num1: 0,
      num2: 0,
      operation: "+",
    };
  },
  computed: {
    result() {
      switch (this.operation) {
        case "+": return this.num1 + this.num2;
        case "-": return this.num1 - this.num2;
        case "*": return this.num1 * this.num2;
        case "/": return this.num2 !== 0 ? this.num1 / this.num2 : "Erro: divisão por zero";
        default: return 0;
      }
    }
  }
}
</script>

<style>
.calculator {
  max-width: 400px;
  margin: 50px auto;
  text-align: center;
  font-family: Arial, sans-serif;
}

input, select {
  padding: 10px;
  margin: 10px 0;
  width: 80%;
  font-size: 16px;
}

h2 {
  margin-top: 20px;
}
</style>
