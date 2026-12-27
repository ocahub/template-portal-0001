<script setup lang="ts">
// Titulo e icone do portal. A identidade nao vem no build (o portal nao e uma loja): sem esperar
// por ela, a primeira pagina gerada saia sem o nome. Mesma chave do useRhStore.
await useFetch<ReturnType<typeof useRhStore>['value']>(useRhApi(), { key: 'rhfactor:store', default: () => null })
const store = useRhStore()
// Icone da aba e imagem de compartilhamento vem do cabecalho do site. A imagem fixa do painel
// (Loja > SEO) tem prioridade, e as paginas com foto propria (imovel) sobrescrevem.
const { global } = useRhSite()
const seo = useRhSeo()
const header = computed(() => global('header')?.props ?? {})
const siteUrl = String((useRuntimeConfig().public.rhfactor as { siteUrl?: string }).siteUrl ?? '') || useRequestURL().origin
const share = computed(() => (!seo.image.value && header.value.shareImage ? new URL(header.value.shareImage, siteUrl).href : undefined))
useHead({
  titleTemplate: title => (title && title !== store.value?.name ? title : store.value?.name ?? 'Imobiliária'),
  link: [{ rel: 'icon', href: computed(() => header.value.icon || store.value?.logoUrl || '/favicon.ico') }],
  meta: [
    { property: 'og:image', content: share },
    { name: 'twitter:card', content: computed(() => (share.value ? 'summary_large_image' : undefined)) }
  ]
})
</script>

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
