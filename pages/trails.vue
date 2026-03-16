<template>
  <NuxtLayout>
    <div>
      <h1 class="text-2xl font-bold mb-4">Hiking Trails</h1>
      <p class="mb-6 text-gray-600">Manage hiking trails here.</p>

```
  <div class="overflow-x-auto">
    <table class="min-w-full border border-gray-200 rounded-lg">
      <thead class="bg-green-600 text-white">
        <tr>
          <th class="px-4 py-2 text-left">Trail Name</th>
          <th class="px-4 py-2 text-left">Location</th>
          <th class="px-4 py-2 text-left">Difficulty</th>
          <th class="px-4 py-2 text-left">Distance</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="trail in trails" :key="trail.id" class="border-t">
          <td class="px-4 py-2">{{ trail.name }}</td>
          <td class="px-4 py-2">{{ trail.location }}</td>
          <td class="px-4 py-2">{{ trail.difficulty }}</td>
          <td class="px-4 py-2">{{ trail.distance }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
```

  </NuxtLayout>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const trails = ref([
  { id: 1, name: "Mount Apo Trail", location: "Davao", difficulty: "Hard", distance: "12 km" },
  { id: 2, name: "Eden Nature Trail", location: "Davao", difficulty: "Easy", distance: "4 km" },
  { id: 3, name: "Mt. Talomo Trail", location: "Davao", difficulty: "Medium", distance: "7 km" },
  { id: 4, name: "Mt. Hamiguitan Trail", location: "Davao Oriental", difficulty: "Hard", distance: "10 km" }
])
</script>
