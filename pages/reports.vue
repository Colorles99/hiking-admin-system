<template>
  <NuxtLayout>
    <div>
      <h1 class="text-2xl font-bold mb-6">Reports</h1>
      <p class="mb-6 text-gray-600">View hiking reports and statistics.</p>

```
  <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

    <div class="bg-white shadow rounded-lg p-6 border">
      <h2 class="text-lg font-semibold text-gray-700">Total Hikers</h2>
      <p class="text-3xl font-bold text-green-600 mt-2">120</p>
    </div>

    <div class="bg-white shadow rounded-lg p-6 border">
      <h2 class="text-lg font-semibold text-gray-700">Active Trails</h2>
      <p class="text-3xl font-bold text-green-600 mt-2">8</p>
    </div>

    <div class="bg-white shadow rounded-lg p-6 border">
      <h2 class="text-lg font-semibold text-gray-700">Tour Packages</h2>
      <p class="text-3xl font-bold text-green-600 mt-2">5</p>
    </div>

  </div>

  <div class="mt-8 bg-white shadow rounded-lg p-6 border">
    <h2 class="text-lg font-semibold mb-4">Recent Hiking Activity</h2>

    <ul class="space-y-2 text-gray-600">
      <li>• 20 hikers joined the Mount Apo hike.</li>
      <li>• 15 hikers completed Eden Nature Trail.</li>
      <li>• 10 hikers registered for Mt. Talomo Trail.</li>
    </ul>
  </div>

</div>
```

  </NuxtLayout>
</template>
