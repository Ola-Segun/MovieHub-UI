<script setup>
import { ref, onMounted } from 'vue';
import Card from 'primevue/card';
import Button from 'primevue/button';
import Carousel from 'primevue/carousel';
import Tag from 'primevue/tag';

// Mock movie data
const movies = ref([
  {
    id: '1',
    name: 'Avatar',
    description: 'A mind-bending sci-fi thriller',
    image: 'Avatar.jpeg', // Replace with actual movie image
    rating: 4.8,
    category: 'Sci-Fi',
    status: 'NEW',
    price: 9.99,
    year: 2010,
    director: 'Christopher Nolan'
  },
  {
    id: '2',
    name: 'Captain America',
    description: 'A tale of hope and perseverance',
    image: 'CaptainAmerica.jpeg',
    rating: 4.9,
    category: 'Drama',
    status: 'CLASSIC',
    price: 8.99,
    year: 1994,
    director: 'Frank Darabont'
  },
  {
    id: '3',
    name: 'The Croods',
    description: 'Space exploration and time dilation',
    image: 'Croods.jpeg',
    rating: 4.7,
    category: 'Sci-Fi',
    status: 'TRENDING',
    price: 10.99,
    year: 2014,
    director: 'Christopher Nolan'
  },
  {
    id: '4',
    name: 'Doctor Strange',
    description: 'Batman faces his greatest challenge',
    image: 'DoctorStrange.jpeg',
    rating: 4.8,
    category: 'Action',
    status: 'CLASSIC',
    price: 9.99,
    year: 2008,
    director: 'Christopher Nolan'
  },
  {
    id: '5',
    name: 'Moana',
    description: 'Interconnected crime stories',
    image: 'Moana.jpeg',
    rating: 4.7,
    category: 'Crime',
    status: 'CLASSIC',
    price: 8.99,
    year: 1994,
    director: 'Quentin Tarantino'
  }
  ,
  {
    id: '6',
    name: 'World War Z',
    description: 'Interconnected crime stories',
    image: 'World War Z.jpeg',
    rating: 4.7,
    category: 'Crime',
    status: 'CLASSIC',
    price: 8.99,
    year: 1994,
    director: 'Quentin Tarantino'
  }
]);

const responsiveOptions = ref([
{
    breakpoint: '1535px',
    numVisible: 3,
    numScroll: 1
  },
{
    breakpoint: '1280px',
    numVisible: 3,
    numScroll: 1
  },
  {
    breakpoint: '1024px',
    numVisible: 2,
    numScroll: 1
  },
  {
    breakpoint: '768px',
    numVisible: 2,
    numScroll: 1
  },
  {
    breakpoint: '460px',
    numVisible: 1,
    numScroll: 1
  }
]);

// Status severity function
const getSeverity = (status) => {
  switch (status) {
    case 'NEW':
      return 'success';
    case 'TRENDING':
      return 'warning';
    case 'CLASSIC':
      return 'info';
    default:
      return null;
  }
};

// Load fonts
onMounted(() => {
  console.log('Component mounted, custom fonts should be loaded');
});
</script>

<template>
  <div class="w-full overflow-hidden font-montserrat">
    <Card class="hero-card">
      <template #title>
        <div class="flex flex-col justify-between h-full mb-3">
          <div class="grid gap-3">
            <h1
              class="text-4xl lg:text-6xl md:text-4xl sm:text-4xl font-bold font-Dosis tracking-wide uppercase text-[#e94560] m-0 leading-none shadow-text">
              MovieHub
            </h1>
            <p class="text-xl font-semibold font-poppins text-white mt-1">
              Your One Stop for Movie Info and Reviews
            </p>
            <p class="text-base font-poppins text-white/70 leading-relaxed max-w-xl">
              Discover the latest movies, read reviews, and keep track of your watchlist.
            </p>
          </div>
          <Button class="view-button mt-3">
            View Latest
            <i class="pi pi-angle-right ml-2"></i>
          </Button>
        </div>
      </template>

      <template #content>
        <div class="w-full overflow-hidden">
          <Carousel :value="movies" :numVisible="4" :numScroll="1" :responsiveOptions="responsiveOptions"
      :showNavigators="false" :circular="true" :autoplayInterval="5000"  class="w-full">
            <template #item="slotProps">
              <div class="movie-card">
                <div class="relative mb-3 overflow-hidden rounded-lg">
                  <img :src="'/images/' + slotProps.data.image"
                    :alt="slotProps.data.name"
                    class="w-full h-96 object-cover rounded-lg transition-transform duration-500" />
                  <div class="movie-rating">
                    <i class="pi pi-star-fill"></i>
                    <span>{{ slotProps.data.rating }}</span>
                  </div>
                  <div class="movie-overlay">
                    <div class="font-Dosis text-white text-lg font-semibold">{{ slotProps.data.year }}</div>
                    <div class="font-poppins text-white/80 text-sm italic">{{ slotProps.data.director }}</div>
                  </div>
                </div>
                <div class="flex justify-between gap-2">
                  <h3 class="movie-name font-Dosis text-xl font-semibold text-white tracking-wider line-clamp-1">{{ slotProps.data.name }}</h3>
                  <div class="flex gap-1">
                    <Button icon="pi pi-heart" severity="secondary" outlined size="small" class="fav-btn" />
                    <Button icon="pi pi-bookmark" size="small" class="bookmark-btn" />
                  </div>
                </div>
              </div>
            </template>
          </Carousel>
        </div>
      </template>
    </Card>
  </div>
</template>



<style scoped>
.font-bebas {
  font-family: 'Bebas Neue', sans-serif;
}
.font-Dosis{
  font-family: 'Dosis', sans-serif;
}

.font-poppins {
  font-family: 'Poppins', sans-serif;
}

.font-montserrat {
  font-family: 'Montserrat', sans-serif;
}

.shadow-text {
  text-shadow: 3px 3px 0px rgba(0, 0, 0, 0.2);
}

.p-card {
  background: linear-gradient(to right, #453d3896, #1c1917a9);
  width: 100%;
  max-width: 100%;
  border-radius: 0.75rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  padding: 1rem;
  @apply mx-2
}

.p-carousel-item-list{
  transition: all ease-in-out;
}

.p-carousel-indicator-button{
  width: 10px !important;
}

.view-button {
  font-family: 'Poppins', sans-serif;
  font-weight: 600;
  background: #e94560 !important;
  border: none !important;
  border-radius: 30px !important;
  padding: 0.6rem 1.2rem !important;
  transition: transform 0.3s, box-shadow 0.3s !important;
  width: fit-content;
}

.view-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(233, 69, 96, 0.4);
}

.movie-card {
  background: rgba(255, 255, 255, 0.05);
  border-radius: 0.75rem;
  margin: 0.25rem;
  padding: 0.75rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  height: 100%;
  display: flex;
  flex-direction: column;
  border: 1px solid #ffffff1a;
}

.movie-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
  border-color: rgba(233, 69, 96, 0.3);
}

.movie-card:hover img {
  transform: scale(1.05);
}

.movie-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  padding: 0.75rem;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
  opacity: 0;
  transition: opacity 0.3s;
  display: flex;
  justify-content: space-between;
}

.movie-card:hover .movie-overlay {
  opacity: 1;
}

.movie-rating {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: #1c19177b;
  padding: 0.2rem 0.5rem;
  border-radius: 30px;
  position: absolute;
  left: 0.5rem;
  top: 0.5rem;
  z-index: 2;
}

.movie-rating i {
  color: #ffd700;
}

.movie-rating span {
  font-family: 'Poppins', sans-serif;
  font-weight: 600;
  color: #fff;
}

.fav-btn,
.bookmark-btn {
  border-radius: 50% !important;
  width: 2rem !important;
  height: 2rem !important;
  transition: transform 0.2s, background-color 0.2s !important;
}

.fav-btn:hover,
.bookmark-btn:hover {
  transform: scale(1.1);
}

.bookmark-btn {
  background: #e94560 !important;
  border-color: #e94560 !important;
}

/* PrimeVue Carousel Overrides */
:deep(.p-carousel-viewport) {
  padding: 8px 0;
}

:deep(.p-carousel-indicators .p-carousel-indicator.p-highlight button) {
  background-color: #e94560 !important;
}

:deep(.p-carousel-prev),
:deep(.p-carousel-next) {
  background: rgba(233, 69, 96, 0.2) !important;
  border-radius: 50% !important;
  margin: 0 0.5rem;
  transition: background 0.3s !important;
}

:deep(.p-carousel-prev:hover),
:deep(.p-carousel-next:hover) {
  background: rgba(233, 69, 96, 0.5) !important;
}
</style>
<!-- <style scoped>
    .p-card{
        background: linear-gradient(to right, #453d3896, #1c1917a9);
    }

    /* .p-carousel-item-list .p-carousel-item:nth-child(0){
        border: none;
    }
     */

    .p-carousel-item{
        border: none;
    }
    /* :deep(.p-card .p-card-body){
        display: flex !important;
        flex-direction: row !important;
    }

    :deep(.p-card-caption){
        width: fit-content;
    } */


</style> -->