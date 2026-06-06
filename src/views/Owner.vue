<script setup>
import { useRoute } from "vue-router";
import products from "../data/products.json";

const route = useRoute();
const product = products.find(
    (product) => product.id === parseInt(route.params.id)
);
</script>

<template>
    <div v-if="owner">
        <h1>Owner</h1>
        <div>
            <h3>{{ product.owner.name }} - ${{ product.owner.email }}</h3>
        </div>
    </div>
    <div v-else>
        <h1>Owner Not Found</h1>
    </div>
</template>