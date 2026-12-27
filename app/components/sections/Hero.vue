<script setup lang="ts">
/**
 * Abertura: a foto da orla, a palavra gigante ATRAS dos predios e a busca apoiada na borda.
 * Tres camadas no mesmo desenho (foto, palavra, recorte dos predios): as medidas sao as da
 * foto (1599 x 900), entao a palavra acompanha a imagem em qualquer tela. Sem o recorte, a
 * palavra fica sobre a foto.
 */
const props = defineProps<{ section: { id: string, props: Record<string, any> } }>()
const p = computed(() => props.section.props)
useHead(() => ({ link: p.value.image ? [{ rel: 'preload', as: 'image', href: p.value.image, fetchpriority: 'high' }] : [] }))
</script>

<template>
  <section class="t-hero">
    <div class="t-hero__frame">
      <svg class="t-hero__scene" viewBox="0 0 1599 900" preserveAspectRatio="xMidYMin slice" aria-hidden="true">
        <image v-if="p.image" :href="p.image" width="1599" height="900" preserveAspectRatio="xMidYMid slice" />
        <text v-if="p.word" class="t-hero__word" x="800" y="345" text-anchor="middle" textLength="1400" lengthAdjust="spacingAndGlyphs">{{ p.word }}</text>
        <text v-if="p.wordShort || p.word" class="t-hero__word t-hero__word--short" x="905" y="375" text-anchor="middle">{{ p.wordShort || p.word }}</text>
        <image v-if="p.cutout" :href="p.cutout" width="1599" height="900" preserveAspectRatio="xMidYMid slice" />
      </svg>
      <div class="t-hero__shade" />
      <div class="t-hero__copy t-wrap">
        <div>
          <RhText tag="p" class="t-eyebrow" path="eyebrow" :value="p.eyebrow" ph="Chamada pequena" />
          <RhText tag="h1" class="t-h1" path="title" :value="p.title" ph="Título" />
        </div>
        <RhText tag="p" class="t-lead" path="subtitle" :value="p.subtitle" ph="Subtítulo" ml />
      </div>
    </div>
    <div class="t-wrap">
      <RhPropertySearchBox class="t-search" :ops="p.ops ?? []" :chips="p.chips ?? []">
        <template #chip="{ index }"><RhText :path="`chips.${index}.label`" :value="p.chips[index].label" ph="Característica" /></template>
      </RhPropertySearchBox>
    </div>
  </section>
</template>
