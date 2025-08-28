<script setup>
import { provide, ref} from 'vue';
import ChildComponent from './ChildComponent.vue';

const user = ref({
  name: 'Doe Frolian',
  age: 25,
  email: 'dev@gmail.com',
  category: 'ITS',
  role: 'Developer'

})

provide('user', user)
</script>

<template>
  <div>
    <ChildComponent />
  </div>

</template>
