<template>
  <div class="flex min-h-0 flex-1">
    <main class="flex min-h-0 flex-1 flex-col gap-4 p-4 md:flex-row">
      <!-- igual que en el html: caja con overflow-auto y la imagen al doble de ancho = zoom x2 simulando un mapa interactivo -->
      <div class="min-h-0 flex-1 overflow-auto border-4 border-[#FF7A60]">
        <img src="../gta6map.webp" alt="Mapa del estado de Leonida de GTA VI" class="block w-[200%] max-w-none" />
      </div>

      <!-- las cards ubicadas a la derecha del mapa -->
      <!-- le paso el array de lugares a ListaLugares por props con :lugares -->
      <ListaLugares :lugares="lugares" />
    </main>
  </div>
</template>

<script>
import ListaLugares from "../components/ListaLugares.vue";

export default {
  name: "Mapa",
  components: { ListaLugares },
  data() {
    return {
      /*********** DATOS DE LUGARES DE LEONIDA **************/
      lugares: [
        { id: 1, nombre: "Ocean Drive", zona: "Vice City", tipo: "playa", emoji: "🏖️", descripcion: "Paseo con luces de neón, coches de primera línea y la mejor playa de la ciudad." },
        { id: 2, nombre: "Little Habana", zona: "Vice City", tipo: "ciudad", emoji: "🌆", descripcion: "Barrio bohemio con cafeterías, música en la calle y mucho movimiento de turistas." },
        { id: 3, nombre: "Puerto de Vice", zona: "Vice City", tipo: "negocio", emoji: "🚢", descripcion: "Contenedores, grúas y cargamentos que nadie revisa. Cuidado con las pandillas!" },
        { id: 4, nombre: "Leonida Keys", zona: "Leonida Keys", tipo: "playa", emoji: "🏝️", descripcion: "Islas pequeñas unidas entre sí por puentes largos, ideal para ir en barco." },
        { id: 5, nombre: "Grassrivers", zona: "Grassrivers", tipo: "naturaleza", emoji: "🐊", descripcion: "Pantanos llenos de caimanes, mejor no bajes de tu lancha!" },
        { id: 6, nombre: "Port Gellhorn", zona: "Port Gellhorn", tipo: "ciudad", emoji: "🏚️", descripcion: "Ciudad costera venida a menos, moteles y gasolineras viejas." },
        { id: 7, nombre: "Ambrosia", zona: "Ambrosia", tipo: "negocio", emoji: "🏭", descripcion: "Zona industrial con refinerías de azúcar y humo todo el día." },
        { id: 8, nombre: "Mount Kalaga", zona: "Mount Kalaga", tipo: "naturaleza", emoji: "⛰️", descripcion: "Parque natural al norte, rutas de quads y lagos." },
      ],
      /**************************************/
    };
  },
};
</script>

<style></style>
