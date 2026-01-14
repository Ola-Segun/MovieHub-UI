<script setup></script>

<template>
  <div class="flex items-center mb-4">
    <div class="title flex items-center text-xl font-semibold w-fit h-7 text-stone-300">
      Movie Highlights
    </div>
    <!-- <i class="pi pi-angle-right" style="font-size: medium;"></i> -->
  </div>
  <div class="grid gap-5">
    <div class="rank-card relative h-fit py-4">
      <img :src="'/SVG/gridNet.svg'" alt="" class="grid-net absolute w-full h-full object-cover overflow-hidden" />
      <div class="rank-card-content relative z-10 flex justify-around items-center w-full h-full">
        <div class="card-title grid">
          <img :src="'/SVG/ChartUp.svg'" class="text-stone-200 justify-self-center w-10" />
          <h3 class="text-xl font-semibold text-stone-300">Trending Now</h3>
          <div class=" hover:cursor-pointer hover:text-rose-400 transition-all font-semibold w-fit flex items-baseline h-fit">
            <p>Explore</p>
            <span><i class="pi pi-angle-right" style="line-height: 0px"></i></span>
          </div>
        </div>
        <div class="movie-ranks-group relative grid self-center w-[55%]">
          <div class="movie-card flex items-baseline self-baseline gap-3 justify-between w-full">
            <div class="ranked-movie second h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/SilverMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/Luca.jpeg'" alt="" class="w-28 h-fit" />
            </div>
            <div class="ranked-movie first h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/GoldMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/Wanda.jpeg'" alt="" class="w-32 h-fit" />
            </div>
            <div class="ranked-movie third h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/BronzeMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/MazeRunner.jpeg'" alt="" class="w-24 h-fit" />
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="rank-card relative h-fit py-4">
      <img :src="'/SVG/gridNet.svg'" alt="" class="grid-net absolute w-full h-full object-cover overflow-hidden" />
      <div class="rank-card-content relative z-10 flex justify-around items-center w-full h-full">
        <div class="card-title grid">
          <img :src="'/SVG/Badge.svg'" class="text-stone-200 justify-self-center w-10" />
          <h3 class="text-xl font-semibold text-stone-300">Top Rated</h3>
          <div class=" hover:cursor-pointer hover:text-rose-400 transition-all font-semibold w-fit flex items-baseline h-fit">
            <p>Explore</p>
            <span><i class="pi pi-angle-right" style="line-height: 0px"></i></span>
          </div>
        </div>
        <div class="movie-ranks-group relative grid self-center w-[55%]">
          <div class="movie-card flex items-baseline self-baseline gap-3 justify-between w-full">
            <div class="ranked-movie second h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/SilverMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/ONWARD.jpeg'" alt="" class="w-28 h-fit" />
            </div>
            <div class="ranked-movie first h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/GoldMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/Matrix.jpeg'" alt="" class="w-32 h-fit" />
            </div>
            <div class="ranked-movie third h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/BronzeMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/Maleficent.jpeg'" alt="" class="w-24 h-fit" />
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="rank-card relative h-fit py-4">
      <img :src="'/SVG/gridNet.svg'" alt="" class="grid-net absolute w-full h-full object-cover overflow-hidden" />
      <div class="rank-card-content relative z-10 flex justify-around items-center w-full h-full">
        <div class="card-title grid">
          <img :src="'/SVG/Calendar.svg'" class="text-stone-200 justify-self-center w-10" />
          <h3 class="text-xl font-semibold text-stone-300">Coming Soon</h3>
          <div class=" hover:cursor-pointer hover:text-rose-400 transition-all font-semibold w-fit flex items-baseline h-fit">
            <p>Explore</p>
            <span><i class="pi pi-angle-right" style="line-height: 0px"></i></span>
          </div>
        </div>
        <div class="movie-ranks-group relative grid self-center w-[55%]">
          <div class="movie-card flex items-baseline self-baseline gap-3 justify-between w-full">
            <div class="ranked-movie second h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/SilverMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/GuardiansOfTheGalaxy.jpeg'" alt="" class="w-28 h-fit" />
            </div>
            <div class="ranked-movie first h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/GoldMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/ArcanePoster.jpeg'" alt="" class="w-32 h-fit" />
            </div>
            <div class="ranked-movie third h-full">
              <div class="medal-overlay">
                <img :src="'/SVG/BronzeMedal.svg'" alt="" class="rank-medal">
              </div>
              <img :src="'/images/Marvel.jpeg'" alt="" class="w-24 h-fit" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
span {
  @apply p-0 m-0;
}

.rank-card {
  @apply w-full rounded-xl transition-all border border-[#ffffff27] hover:border-[#e945606a];
  background: linear-gradient(to right, #453d3895, #1c1917a9);
  /* clip-path: inset(-40px 0 0 0); */
  /* background: #fff; */
  overflow: hidden;
}

.rank-card:hover {
  box-shadow: 0 15px 30px #0000007c;
}

.rank-card img.grid-net {
  @apply rounded-xl bottom-0;
  transition: all 0.3s ease;
}

.rank-card:hover img.grid-net {
  @apply rounded-xl;
  transform: scale(1.05);
}

.movie-ranks-group {
  @apply w-fit
}

.rank-card-content {}

.ranked-movie {
  @apply relative overflow-hidden rounded-lg border-2 border-[#ffffff27] hover:border-[#e945606a] hover:scale-105 hover:-translate-y-1;
  transition: all 0.3s ease;
  /* transform: translateY(-5px); */
}


.medal-overlay {
  position: absolute;
  top: 0;
  left: 0;
  height: fit-content;
  width: 100%;
  padding: 0.3rem;
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.574), transparent);
  display: flex;
  justify-content: space-between;
}


.ranked-movie:hover .rank-medal {
  animation: animMedal 2s infinite ease-in-out;
}

@keyframes animMedal {
  0% {
    transform: translateY(5px);
  }

  50% {
    transform: translateY(-5px);
  }

  100% {
    transform: translateY(5px);
  }
}

.ranked-movie.first {
  @apply border-yellow-500;
}

.ranked-movie.second {
  @apply border-yellow-800;
}

.ranked-movie.third {
  @apply border-gray-600;
}

.ranked-movie img {
  @apply rounded-lg
}

@media (max-width: 590px) {

  /* .ranked-movie.first {
    @apply w-28
}
.ranked-movie.second {
  @apply w-24
} */
  .ranked-movie.third {
    /* @apply */
    display: none !important;
  }
}

@media (max-width: 1279px) {

  /* .ranked-movie.first {
    @apply w-28
}
.ranked-movie.second {
  @apply w-24
} */
  .ranked-movie.third {
    /* @apply */
    display: none;
  }
}

@media (max-width: 1024px) {

  /* .ranked-movie.first {
    @apply w-28
}
.ranked-movie.second {
  @apply w-24
} */
  .ranked-movie.third {
    /* @apply */
    display: block;
  }
}

@media (max-width: 1024px) {
  .card-title h3 {
    font-size: medium;
  }

  .card-title img {
    @apply w-8
  }
}

@media (max-width: 420px) {
  .rank-card-content {
    @apply grid gap-3
  }

  .rank-card-content .card-title {
    @apply flex items-end gap-1
  }

  .rank-card-content .card-title p {
    display: none !important  ;
  }
}
</style>
