<script setup lang="ts">
const paths = {
  github:
    "M12 1C5.9 1 1 6 1 12.1c0 4.9 3.2 9.1 7.5 10.5.6.1.8-.2.8-.5v-2.2c-3.1.7-3.8-1.3-3.8-1.3-.5-1.3-1.2-1.6-1.2-1.6-1-.7.1-.7.1-.7 1.1.1 1.7 1.2 1.7 1.2 1 1.7 2.6 1.2 3.2.9.1-.7.4-1.2.7-1.5-2.5-.3-5.1-1.3-5.1-5.5 0-1.2.4-2.2 1.1-3-.1-.3-.5-1.4.1-3 0 0 .9-.3 3.1 1.2a10.6 10.6 0 0 1 5.6 0c2.1-1.5 3-1.2 3-1.2.7 1.6.3 2.7.2 3 .7.8 1.1 1.8 1.1 3 0 4.2-2.6 5.2-5.1 5.5.4.4.8 1 .8 2v3.2c0 .3.2.6.8.5a11.1 11.1 0 0 0-3.6-21.6Z",
  telegram:
    "M2 10.6 20.7 3c1-.4 1.7.1 1.4 1.6l-3.2 15c-.2 1.1-.9 1.3-1.8.8l-5-3.7-2.4 2.4c-.3.3-.5.5-1 .5l.4-5.1 9.4-8.4c.4-.4-.1-.6-.6-.3L6.3 13.2l-4.4-1.4c-1-.3-1-.9.1-1.2Z",
  external: "M5 19 19 5M6 5h13v13",
  down: "M12 4v16m-7-7 7 7 7-7",
  up: "M12 20V4m-7 7 7-7 7 7",
  menu: "M3 6h18M3 12h18M3 18h18",
  close: "m5 5 14 14M5 19 19 5",
  education: "m1 9 11-5 11 5-11 5zM5 11v6q7 5 14 0v-6m3-1v6",
  location:
    "M20 10q0 5-8 12-8-7-8-12a8 8 0 0 1 16 0M15 10a3 3 0 1 1-6 0 3 3 0 0 1 6 0",
  mail: "M2 5h20v14H2zM2 6l10 7L22 6",
  code: "m7 7-5 5 5 5m10-10 5 5-5 5m-4-14-2 18",
  server: "M3 3h18v7H3zM3 14h18v7H3zM6 6.5h1m-1 11h1",
  phone: "M6 2h12v20H6zm5 17h2",
  calendar: "M3 5h18v16H3zm4-3v6m10-6v6M3 11h18",
  bot: "M4 8h16v12H4zm8 0V4m-2 0h4m-6 9v2m8-2v2M1 12v4m22-4v4",
};
defineProps<{ name: keyof typeof paths }>();
</script>

<template>
  <svg viewBox="0 0 24 24" width="20" height="20" aria-hidden="true">
    <path
      v-if="name === 'github' || name === 'telegram'"
      :d="paths[name]"
      fill="currentColor"
    />
    <path
      v-else
      :d="paths[name]"
      fill="none"
      stroke="currentColor"
      stroke-width="1.8"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
  </svg>
</template>
