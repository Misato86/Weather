<script setup>
document.title = 'Users'
//import UserCard from '@/components/UserCard.vue'
import UserCard from '@/components/UserCard.vue'
import kjell from '@/assets/images/kjell.png'
import userData from '@/assets/data/users.json'
import UsersList from '@/components/UsersList.vue'
import { ref } from 'vue'

const users = ref(userData)
</script>

<template>
  <div class="users">
    <h1>Användarsida</h1>

    <UserCard :user="{ id: 1, namn: 'Kjell', image: kjell }" />
    <UsersList :user-list="users" />
  </div>
</template>

<style scoped></style>
