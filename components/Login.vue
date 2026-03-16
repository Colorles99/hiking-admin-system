<template>
  <div class="flex min-h-full flex-1 flex-col justify-center py-12 sm:px-6 lg:px-8 bg-green-50">

```
<div class="sm:mx-auto sm:w-full sm:max-w-md text-center">
  
  <!-- Hiking Logo -->
  <img
    class="mx-auto h-16 w-auto"
    src="https://cdn-icons-png.flaticon.com/512/684/684908.png"
    alt="Hiking System"
  />

  <h1 class="mt-4 text-3xl font-bold text-green-700">
    Hiking Tour Organizer
  </h1>

  <h2 class="mt-2 text-lg text-gray-600">
    Admin Login
  </h2>
</div>

<div class="mt-10 sm:mx-auto sm:w-full sm:max-w-md">

  <div class="bg-white px-8 py-10 shadow-lg rounded-lg">

    <form class="space-y-6" @submit.prevent="handleSubmit">

      <div>
        <label class="block text-sm font-medium text-gray-700">
          Email
        </label>

        <input
          type="email"
          required
          class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-green-600 focus:ring-green-600"
        />
      </div>

      <div>
        <label class="block text-sm font-medium text-gray-700">
          Password
        </label>

        <input
          type="password"
          required
          class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-green-600 focus:ring-green-600"
        />
      </div>

      <button
        type="submit"
        class="w-full bg-green-600 text-white py-2 rounded-md font-semibold hover:bg-green-500 transition"
      >
        Sign In
      </button>

    </form>

  </div>

</div>
```

  </div>
</template>

<script setup lang="ts">
const handleSubmit = async () => {
  await navigateTo('/dashboard')
}
</script>
