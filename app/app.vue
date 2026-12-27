<script setup lang="ts">
// Titulo e icone do portal. A identidade nao vem no build (o portal nao e uma loja): sem esperar
// por ela, a primeira pagina gerada saia sem o nome. Mesma chave do useRhStore.
await useFetch<ReturnType<typeof useRhStore>['value']>(useRhApi(), { key: 'rhfactor:store', default: () => null })
const store = useRhStore()
useHead({
  titleTemplate: title => (title && title !== store.value?.name ? title : store.value?.name ?? 'Imobiliária'),
  link: [{ rel: 'icon', href: store.value?.logoUrl ?? '/favicon.ico' }]
})
</script>

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
