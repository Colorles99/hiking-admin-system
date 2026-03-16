<template>
  <NuxtLayout>
    <div>
      <h1 class="text-2xl font-bold mb-4">Hiking Packages</h1>
      <p class="mb-6 text-gray-600">Manage hiking tour packages and schedules.</p>

```
  <div class="overflow-x-auto">
    <table class="min-w-full border border-gray-200 rounded-lg">
      <thead class="bg-green-600 text-white">
        <tr>
          <th class="px-4 py-2 text-left">Package Name</th>
          <th class="px-4 py-2 text-left">Trail</th>
          <th class="px-4 py-2 text-left">Price</th>
          <th class="px-4 py-2 text-left">Schedule</th>
        </tr>
      </thead>

      <tbody>
        <tr v-for="pkg in packages" :key="pkg.id" class="border-t">
          <td class="px-4 py-2">{{ pkg.name }}</td>
          <td class="px-4 py-2">{{ pkg.trail }}</td>
          <td class="px-4 py-2">{{ pkg.price }}</td>
          <td class="px-4 py-2">{{ pkg.schedule }}</td>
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

const packages = ref([
  { id: 1, name: "Beginner Adventure", trail: "Eden Nature Trail", price: "₱1500", schedule: "Saturday" },
  { id: 2, name: "Mountain Explorer", trail: "Mt. Talomo Trail", price: "₱2500", schedule: "Sunday" },
  { id: 3, name: "Extreme Hike", trail: "Mount Apo Trail", price: "₱4000", schedule: "Monthly" },
  { id: 4, name: "Nature Walk", trail: "Hamiguitan Trail", price: "₱2000", schedule: "Saturday" }
])
</script>
