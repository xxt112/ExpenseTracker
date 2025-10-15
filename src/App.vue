<template>
  <Header />           
  <div class="container">
    <Balance :total="total" />  
    <IncomeExpense :income="+income" :expense="+expense" />  
    <TranscationList :transactions="transactions" @transactionDeleted="handelTransactionDeleted" />  
    <AddTranscation @transactionSubmitted="handelTranscationSubmitted" />  
  </div>
</template>

<script setup>
import Header from './components/Header.vue';
import Balance from './components/Balance.vue';
import IncomeExpense from './components/IncomeExpense.vue';
import TranscationList from './components/TranscationList.vue';
import AddTranscation from './components/AddTranscation.vue';
import { ref , computed , onMounted } from 'vue';
import { useToast } from 'vue-toastification';

const toast = useToast();

const transactions = ref([]);

onMounted(() => {
  const savedTransactions = JSON.parse(localStorage.getItem('transactions'));

  if (savedTransactions) {
    transactions.value = savedTransactions;
  }
});

// GET Total balance
const total = computed(() => {
  return transactions.value.reduce((acc, transaction)=>{
    return acc + transaction.amount;
  }, 0)
  .toFixed(2);
});

// GET Income
const income = computed(() => {
  return transactions.value
  .filter((transaction)=> transaction.amount > 0 )
  .reduce((acc, transaction)=>{
    return acc + transaction.amount;
  }, 0)
  .toFixed(2);
});

// GET Expense
const expense = computed(() => {
  return transactions.value
  .filter((transaction)=> transaction.amount < 0 )
  .reduce((acc, transaction)=>{
    return acc + transaction.amount;
  }, 0)
  .toFixed(2);
});

// Add new transaction
const handelTranscationSubmitted = (transactionData) => {
  transactions.value.push({
    id: generateUniqueID(),
    text: transactionData.text,
    amount: transactionData.amount,
  });

  saveTransactionsToLocalStorage();

  toast.success("Transaction added");
};

// Generate unique ID
const generateUniqueID = () => {
  return Math.floor(Math.random() * 100000000);
};

// Delete transaction
const handelTransactionDeleted = (id) => {
  transactions.value = transactions.value
  .filter((transaction) => transaction.id !== id);

  toast.success("Transaction deleted");
  saveTransactionsToLocalStorage();
};

// Save to local storage
const saveTransactionsToLocalStorage = () => {
  localStorage.setItem('transactions', JSON.stringify(transactions.value));

};

</script>
