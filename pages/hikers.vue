<template>
  <NuxtLayout>
    <div>
      <h1 class="text-2xl font-bold mb-4">Hikers</h1>
      <p class="mb-6 text-gray-600">List of registered hikers.</p>

```
  <div class="overflow-x-auto">
    <table class="min-w-full border border-gray-200 rounded-lg">
      <thead class="bg-green-600 text-white">
        <tr>
          <th class="px-4 py-2 text-left">Name</th>
          <th class="px-4 py-2 text-left">Email</th>
          <th class="px-4 py-2 text-left">Experience</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="hiker in hikers" :key="hiker.id" class="border-t">
          <td class="px-4 py-2">{{ hiker.name }}</td>
          <td class="px-4 py-2">{{ hiker.email }}</td>
          <td class="px-4 py-2">{{ hiker.level }}</td>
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

const hikers = ref([
  { id: 1, name: "Juan Dela Cruz", email: "juan@email.com", level: "Beginner" },
  { id: 2, name: "Maria Santos", email: "maria@email.com", level: "Intermediate" },
  { id: 3, name: "John Reyes", email: "john@email.com", level: "Advanced" },
  { id: 4, name: "Ana Lopez", email: "ana@email.com", level: "Beginner" }
])
</script>
