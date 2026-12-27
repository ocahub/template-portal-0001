<script setup lang="ts">
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
</script>

<template>
  <section class="t-banner-sec">
    <div class="t-banner">
      <img v-if="p.image" :src="p.image" alt="" loading="lazy">
      <div class="t-wrap t-banner__copy">
        <RhText tag="h2" class="t-h2" path="title" :value="p.title" ph="Título" />
        <div>
          <RhText tag="p" path="subtitle" :value="p.subtitle" ph="Subtítulo" ml />
          <NuxtLink v-if="p.link" class="t-btn t-btn--light" :to="p.link"><RhText path="button" :value="p.button" ph="Botão" /></NuxtLink>
          <RhWhatsappButton v-else class="t-btn t-btn--light" source="banner"><RhText path="button" :value="p.button" ph="Botão" /></RhWhatsappButton>
        </div>
      </div>
    </div>
  </section>
</template>
