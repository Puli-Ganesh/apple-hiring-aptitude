<template>
  <span class="time-ring" :style="{ '--percent': Math.max(0, Math.min(1, fraction)) * 100 + '%', '--ring-color': urgent ? '#b42318' : '#0066cc' }" aria-hidden="true"></span>
</template>

<script setup>
defineProps({ fraction: { type: Number, required: true }, urgent: Boolean })
</script>
