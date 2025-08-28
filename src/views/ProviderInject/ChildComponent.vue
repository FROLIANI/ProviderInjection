
<script setup>
import { inject } from 'vue'

const user = inject('user')
</script>

<template>
  <div>
    <h2>Data Export</h2>
    <p>name - {{ user.name }}</p>
    <p>age - {{ user.age }}</p>
    <p>email - {{ user.email }}</p>
    <p>category - {{ user.category }}</p>
    <p>Role - {{ user.role }}</p>
  </div>
</template>
