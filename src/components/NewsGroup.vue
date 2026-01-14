<script setup>
    import { Card } from 'primevue';
</script>

<template>
    <div class="grid grid-cols-4">
        <Card>
            <template #title>
                <div class="w-full flex justify-between">
        
                    <div class="font-semibold">Simple Title</div>
                    <div class="news-origin text-sm">From: <span class=" text-lime-400 cursor-pointer hover:text-lime-300">x/Twitter</span></div>
                </div>
            </template>
            <template #content>
                <div class="content-grid grid gap-2">
                    <p class="content-des m-0 line-clamp-1">
                        For the Love of everything that we call life and all in between, so we must not let all this go to waste and keep and preserve the existence of life itself
                    </p>
                    <div class="news-image">
                        <img :src="'/images/one.jpg'" alt="" class=" h-full w-full rounded-lg">
                    </div>
                </div>
            </template>
        </Card>
    </div>
</template>

<style scoped>
.p-card {
  background: linear-gradient(to top, #453d3868, #1c1917a9);
  width: 100%;
  max-width: 100%;
  border-radius: 0.75rem;
  box-shadow: 0 1px 5px rgba(0, 0, 0, 0.3);
  padding: .2rem;
  transition: transform 0.3s, box-shadow 0.3s !important;
  transition: transform 0.2s;
  @apply mx-2
}

.p-card:hover{
  background: linear-gradient(to top, #453d38a0, #1c1917a9);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);

}

.content-grid{
    grid-template-columns: 2fr 1.5fr;
}

.news-origin{

}

.news-image{
    @apply w-fit h-fit
}

</style>