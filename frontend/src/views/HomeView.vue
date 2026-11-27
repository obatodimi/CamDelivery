<script setup>
import { ref, onMounted } from 'vue'
import http from '@/api/http'

const etat = ref('Vérification…')

onMounted(async () => {
    try {
        const { data } = await http.get('/health/')
        etat.value = `${data.service} : ${data.status}`
    } catch (e) {
        etat.value = 'API injoignable'
    }
})
</script>

<template>
    <main>
        <h1>CamDelivery</h1>
        <p>{{ etat }}</p>
    </main>
</template>