<template>
<NuxtLayout>
  <h1 class="text-2xl font-bold mb-6">Hiking Admin Dashboard</h1>

  <div class="grid grid-cols-3 gap-6">

    <div class="p-6 bg-white shadow rounded">
      <h2 class="text-lg font-semibold">Total Hikers</h2>
      <p class="text-3xl font-bold text-green-600">120</p>
    </div>

    <div class="p-6 bg-white shadow rounded">
      <h2 class="text-lg font-semibold">Active Trails</h2>
      <p class="text-3xl font-bold text-green-600">8</p>
    </div>

    <div class="p-6 bg-white shadow rounded">
      <h2 class="text-lg font-semibold">Hiking Packages</h2>
      <p class="text-3xl font-bold text-green-600">5</p>
    </div>

  </div>
</NuxtLayout>
</template>

<script setup lang="ts">
</script>