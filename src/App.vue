<template>
  <!-- h-dvh + flex-col: navbar arriba, mapa en medio ocupando todo lo que sobra y footer abajo -->
  <div class="flex h-dvh flex-col bg-gray-100">
    <nav class="flex flex-wrap items-center justify-between gap-4 bg-white px-6 py-3">
      <img src="./gta6logo.png" alt="Logo de GTA VI" class="h-12 transition-all duration-300 hover:scale-110" />
      <h1 class="text-xl font-black md:text-2xl">Bienvenidos a <span class="text-[#C73FC1]">Leonida</span></h1>
      <!-- los enlaces del menú, de momento no llevan a ningún lado -->
      <ul class="flex flex-wrap gap-x-6 gap-y-1">
        <li><a href="#" class="font-bold text-black transition-all duration-300 hover:text-[#A8329F]">Mapa</a></li>
        <li><a href="#" class="font-bold text-black transition-all duration-300 hover:text-[#A8329F]">Consejos</a></li>
        <li><a href="#" class="font-bold text-black transition-all duration-300 hover:text-[#A8329F]">Sobre nosotros</a></li>
        <li><a href="#" class="font-bold text-black transition-all duration-300 hover:text-[#A8329F]">Contacto</a></li>
      </ul>
    </nav>

    <Mapa />

    <footer class="bg-black p-4 text-center text-white">
      <p>Examen final M2 - Desenvolupament d'aplicacions amb tecnologia web - 2026 - Alejandro Luna Ribero</p>
    </footer>
  </div>
</template>

<script>
import Mapa from "./views/Mapa.vue";

export default {
  name: "App",
  components: { Mapa },
};
</script>

<style></style>
