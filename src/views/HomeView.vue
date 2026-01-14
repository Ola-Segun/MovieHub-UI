<script setup>
import HeroSection from '@/components/HeroSection.vue'
import { InputGroup } from 'primevue';
import IconField from 'primevue/iconfield';
import InputIcon from 'primevue/inputicon';
import GenreGrid from '@/components/GenreGrid.vue';
import RankingCards from '@/components/RankingCards.vue';
import NewsGroup from '@/components/NewsGroup.vue';

import { ref } from 'vue';

const value1 = ref(null);

</script>

<template>
  <main>

    <div class="pt-20 mb-5 container grid gap-20">
      <HeroSection />

      <div class="section-two grid grid-cols-2 sm:gap-4 md:gap-6 lg:gap-10 mx-2">
        <div class=" mobile-search">
          <div class="flex items-center mb-4">
            <div class="title flex items-center text-xl font-semibold w-fit h-7 text-stone-300">
              Search Movies
            </div>
            <!-- <i class="pi pi-angle-right" style="font-size: medium;"></i> -->
          </div>
          <IconField class="w-full h-fit mobile-search">
            <InputIcon class="pi pi-search" />
            <InputText v-model="value1" placeholder="Search" />
          </IconField>
        </div>
        <div class="">
          <div class=" desktop-search">
            <div class="flex items-center mb-4">
              <div class="title flex items-center text-xl font-semibold w-fit h-7 text-stone-300">
                Search Movies
              </div>
              <!-- <i class="pi pi-angle-right" style="font-size: medium;"></i> -->
            </div>
            <IconField class="w-full h-fit">
              <InputIcon class="pi pi-search" />
              <InputText v-model="value1" placeholder="Search" />
            </IconField>
          </div>

          <GenreGrid class="mt-16" />
        </div>
        <div class="">
          <RankingCards />
        </div>
      </div>
      <div class="news-section">
        <NewsGroup />
      </div>
    </div>
  </main>
</template>


<style scoped>
.p-iconfield input {
  width: 100%;
  font-size: 20px;
  letter-spacing: 1px;
}

.mobile-search {
  display: none;
}

@media (max-width: 1023px) {
  .mobile-search {
    display: block;
  }

  .desktop-search {
    display: none;
  }

  .section-two {
    @apply grid-cols-1 gap-7
  }
}
</style>