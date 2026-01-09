<script setup   lang="ts">
import { ref, onMounted } from 'vue';
const amount = ref(1);
const fromCurrency = ref('USD');
const toCurrency = ref('EUR');
const result = ref('');
const currencies = ref<string[]>([]);

// Fetch available currencies on component mount
onMounted(async () => {
    try 
    {
//fetch latest rates (base = USD)
        const res = await fetch('https://api.frankfurter.app/latest?from=USD');
        const data = await res.json();
        // Extract currency codes from response keys
        currencies.value = ['USD', ...Object.keys(data.rates)];
    } 
    catch (error) {
        console.error('Error fetching currencies:', error);
    }
});

async function convertCurrency() 
    {
    result.value = '';//Clears previous result
    if (!amount.value || isNaN(amount.value)) 
    {
        result.value = 'Please enter a valid amount.';
        return;
    }
//If the same currency is selected for both this echos the amount back to the user
    if (fromCurrency.value === toCurrency.value) 
    {
        result.value = `${amount.value} ${fromCurrency.value} = ${amount.value} ${toCurrency.value}`;
        return;
    }
    try {
        const res = await fetch(
        `https://api.frankfurter.app/latest?amount=${amount.value}&from=${fromCurrency.value}&to=${toCurrency.value}`
        );
        const data = await res.json();

        const converted = data.rates[toCurrency.value]; // already converted
        result.value = `${amount.value} ${fromCurrency.value} = ${converted.toFixed(2)} ${toCurrency.value}`;
    } catch (error) {
        console.error('Error during conversion:', error);
        result.value = 'Conversion failed. Please try again.';
    }
}
</script>

<template>
    <div class="converter">
        <h2>Currency Converter</h2>
        <div>
            <label>Amount:</label>
            <input type="number" v-model.number="amount" />

        </div>

        <div>
            <label>From:</label>
            <select v-model="fromCurrency">
                <option v-for="cur in currencies" :key="cur" :value="cur">
                    {{ cur }}
                </option>
            </select>   
        </div>

        <div>
            <label>To:</label>
            <select v-model="toCurrency">
                <option v-for="cur in currencies" :key="cur" :value="cur">
                    {{ cur }}
                </option>
            </select>
        </div>
        <button @click="convertCurrency">Convert</button>
        <p v-if="result">{{ result }}</p>
    </div>

</template>

<style scoped>
.converter { max-width: 300px; margin: 2em auto; padding: 1em; border: 1px solid #ddd; border-radius: 8px; }
.converter div { margin-bottom: 0.5em; }
label { margin-right: 0.5em; font-weight: bold; }
input, select { padding: 0.2em; }
button { margin-top: 0.5em; padding: 0.4em 0.8em; }
</style>
