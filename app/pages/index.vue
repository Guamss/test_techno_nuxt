<script lang="ts">
definePageMeta({
  middleware: "is-auth-middleware",
});
</script>
<template>
  <h1>Index page</h1>
  <NuxtTime
    locale="fr-FR"
    year="numeric"
    month="short"
    day="numeric"
    hour="numeric"
    minute="numeric"
    second="numeric"
    :datetime="Date.now()"
  />
  <NuxtLink to="/about">About</NuxtLink>
</template>
