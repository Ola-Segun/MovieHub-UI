<script setup> 
import { ref } from 'vue';
import { RouterLink } from 'vue-router';

import Drawer from 'primevue/drawer';
import Button from 'primevue/button';

import Menu from 'primevue/menu';

import { usePrimeVue } from 'primevue/config';

const PrimeVue = usePrimeVue();

PrimeVue.config.ripple = true;


const visible = ref(false);


const isDarkMode = ref(false);
const toggleDarkMode = () => {
  isDarkMode.value = !isDarkMode.value;
  document.documentElement.classList.toggle('my-app-dark');
};

const mobileMenuOpen = ref(false);

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value;
};

const items = ref([
    {
        label: 'Home',
        icon: 'pi pi-home'
    },
    {
        label: 'Features',
        icon: 'pi pi-star'
    },
    {
        label: 'Projects',
        icon: 'pi pi-search',
        items: [
            {
                label: 'Components',
                icon: 'pi pi-bolt'
            },
            {
                label: 'Blocks',
                icon: 'pi pi-server'
            },
            {
                label: 'UI Kit',
                icon: 'pi pi-pencil'
            }
        ]
    },
    {
        label: 'Contact',
        icon: 'pi pi-envelope'
    }
]);
</script>

<template>
  <nav class="bg-stone-900/80 backdrop-blur-sm fixed w-full z-50">
    <div class="container mx-auto px-8">
      <div class="flex justify-between items-center h-16">
        <!-- Logo -->
        <RouterLink to="/" class="text-2xl font-bold text-primary">
          MovieHub
        </RouterLink>

        <Menubar :model="items" class="desktop-menu" style="display:contents;"/>
        <!-- <Button
            @click="toggleDarkMode"
            class="p-2 rounded-full"
          >
            <i :class="isDarkMode ? 'pi pi-moon' : 'pi pi-sun'" class="text-xl"></i>
          </Button> -->

          <Drawer v-model:visible="visible">
            <template #container="{ closeCallback }">
                <div class="flex flex-col h-full">
                    <div class="flex items-center justify-between px-6 pt-4 shrink-0">
                        <span class="inline-flex items-center gap-2">

            <h1
              class="text-4xl font-bold font-Dosis tracking-wide uppercase text-[#e94560] m-0 leading-none shadow-text">
              MovieHub
            </h1>                        </span>
                        <span>
                            <Button type="button" @click="closeCallback" icon="pi pi-times" rounded outlined></Button>
                        </span>
                    </div>
                    <div class="overflow-y-auto">
                      <Menu :model="items" />
                    </div>
                </div>
            </template>
        </Drawer>
        <Button icon="pi pi-bars drawer-button" @click="visible = true" />

    </div>
  </div>
  </nav>
</template>

<style scoped>
.font-Dosis{
  font-family: 'Dosis', sans-serif;
}

.router-link-active {
  color: #f43f5e;
}

.p-menubar{
    background: #0000;
    border: none;
  }

  :deep(.p-menubar ul.p-menubar-submenu){
    background: #0000;
  }

@media(min-width: 961px){
  .p-button-icon-only{
    display: none !important;
  }

}

@media(max-width: 961px){
  .p-menubar.desktop-menu{
    display: none !important;
  }

}
</style>