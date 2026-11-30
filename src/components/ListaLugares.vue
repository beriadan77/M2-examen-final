<template>
  <div class="flex max-h-[40vh] min-h-0 flex-col gap-4 md:max-h-none md:w-96">
    <!-- dropdown para filtrar los elementos, el v-model guarda el tipo elegido en "filtro" -->
    <select v-model="filtro" class="rounded-lg border-2 border-[#C73FC1] bg-white px-4 py-2 font-bold capitalize">
      <option value="todos">Todos los lugares</option>
      <option v-for="tipo in tipos" :key="tipo" :value="tipo">{{ tipo }}</option>
    </select>

    <!-- overflow-y-auto: si hay muchas cards se hace scroll solo en esta columna -->
    <div class="flex min-h-0 flex-col gap-4 overflow-y-auto pr-1">
      <!-- :lugar y :seleccionada van a las props de LugarCard -->
      <!-- @seleccionar escucha el $emit de la card y llama a mi método con el id que me manda -->
      <LugarCard
        v-for="lugar in lugaresFiltrados"
        :key="lugar.id"
        :lugar="lugar"
        :seleccionada="seleccionado === lugar.id"
        @seleccionar="seleccionar"
      />
    </div>
  </div>
</template>

<script>
import LugarCard from "./LugarCard.vue";

export default {
  name: "ListaLugares",
  components: { LugarCard },
  // props: el array me llega desde la vista Mapa -> <ListaLugares :lugares="lugares" />
  props: {
    lugares: { type: Array, required: true },
  },
  data() {
    return {
      filtro: "todos",
      tipos: ["playa", "ciudad", "negocio", "naturaleza"], // las opciones del dropdown
      seleccionado: null, // aquí guardo el id de la card a la que le hemos hecho click.
    };
  },
  computed: {
    // si es "todos" devuelvo el array entero, si no solo los del tipo elegido
    lugaresFiltrados() {
      if (this.filtro === "todos") return this.lugares;
      return this.lugares.filter((lugar) => lugar.tipo === this.filtro);
    },
  },
  methods: {
    // me llega el id desde el $emit de LugarCard
    // si hago click, la que ya estaba seleccionada se deselecciona, si no selecciono la nueva!
    seleccionar(id) {
      this.seleccionado = this.seleccionado === id ? null : id;
    },
  },
};
</script>

<style></style>
