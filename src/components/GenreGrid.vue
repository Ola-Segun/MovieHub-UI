<script setup>
</script>

<template>
    <div class="grid h-fit">
        <div class="">

            <div class="flex items-center mb-4">
                <div class="title flex items-center text-xl font-semibold w-fit h-7 text-stone-300">
                    Popular Genres
                </div>
                <i class="pi pi-angle-right" style="font-size: medium;"></i>
            </div>
        </div>

        <div class="grid gap-5 grid-cols-2">
            <div class="genre-item">
                <img :src="'/images/ActionJohnWick.jpg'" alt="">
                <div class="genre-overlay">
                    <div class="genre-title">Action</div>
                </div>
            </div>
            <div class="genre-item">
                <img :src="'/images/Drama.jpg'" alt="">
                <div class="genre-overlay">
                    <div class="genre-title">Drama</div>
                </div>
            </div>
            <div class="genre-item">
                <img :src="'/images/RomanceTitanic.jpg'" alt="">
                <div class="genre-overlay">
                    <div class="genre-title">Romance</div>
                </div>
            </div>
            <div class="genre-item">
                <img :src="'/images/Horror.jpg'" alt="">
                <div class="genre-overlay">
                    <div class="genre-title">Horror</div>
                </div>
            </div>
            
        </div>
    </div>
</template>

<style scoped>
    .genre-item{
        @apply bg-stone-800 w-full md:h-[270px] sm:h-[170px] rounded-xl overflow-hidden relative border-[#ffffff1a];
        transition: all .3s ease;
        border: 1px solid #ffffff1a;
    }

    .genre-item img{
        height: 100%;
        @apply rounded-xl object-cover w-full;
        transition: all .3s ease;
    }

    .genre-item:hover{
        transform: translateY(-10px);
  box-shadow: 0 15px 30px #0000007c;
  border-color: #e945607c;
    }

    .genre-item:hover img{
        transform: scale(1.05);

    }

    .genre-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 30%;
  padding: 0.75rem;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.9), transparent);
  opacity: 0;
  transition: opacity 0.3s;
  display: flex;
  justify-content: space-between;
}

.genre-item:hover .genre-overlay {
  opacity: 1;
}

    .genre-title{
        @apply text-xl py-3 absolute bottom-0 text-stone-200;
        text-shadow: #000000ca 2px 2px 4px;
    }
</style>