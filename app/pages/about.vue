<script lang="ts">
definePageMeta({
  middleware: "is-auth-middleware",
});
</script>
<template>
    <h1>{{ $route }}</h1>
    <NuxtLink to="/">Index</NuxtLink>
</template>