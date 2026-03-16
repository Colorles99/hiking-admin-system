<template>
  <NuxtLayout>
    <div>
      <h1 class="text-2xl font-bold mb-4">Hiking System Team</h1>

      <div v-if="team.length === 0">
        Loading team members...
      </div>

      <ul v-else class="space-y-3">
        <li
          v-for="member in team"
          :key="member.id"
          class="p-4 border rounded-lg shadow"
        >
          <p class="font-semibold">{{ member.name }}</p>
          <p class="text-gray-500">{{ member.email }}</p>
        </li>
      </ul>

    </div>
  </NuxtLayout>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { TeamService } from '~/api/Team/TeamService'

interface TeamMember {
  id: number
  name: string
  email: string
}

const team = ref<TeamMember[]>([])

onMounted(() => {
  team.value = [
    { id: 1, name: "Mark Caguioa", email: "mark@hikingsystem.com" },
    { id: 2, name: "Kristine Analasan", email: "kristine@hikingsystem.com" },
    { id: 3, name: "Anikan VillaAbrielle", email: "anikan@hikingsystem.com" },
     { id: 4, name: "James Decastro", email: "james@hikingsystem.com" }
  ]
})
</script>