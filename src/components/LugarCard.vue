<template>
  <!-- si está seleccionada se invierte: fondo magenta oscuro y todo el texto en blanco -->
  <!-- al clicar llamo a seleccionarLugar, que es el que hace el $emit al padre -->
  <div
    @click="seleccionarLugar"
    class="cursor-pointer rounded-lg border-4 p-4 shadow-md transition-all duration-300"
    :class="seleccionada ? 'border-[#A8329F] bg-[#A8329F] text-white' : 'border-[#FF7A60] bg-white hover:border-[#C73FC1]'"
  >
    <h2 class="text-xl font-black">{{ lugar.emoji }} {{ lugar.nombre }}</h2>
    <p class="text-sm" :class="seleccionada ? 'text-white' : 'text-gray-500'">{{ lugar.zona }}</p>
    <p class="mt-2" :class="seleccionada ? 'text-white' : 'text-gray-700'">{{ lugar.descripcion }}</p>
    <!-- la etiqueta también se invierte: blanca con letra magenta -->
    <span
      class="mt-3 inline-block rounded-full px-3 py-1 text-xs font-bold capitalize transition-all duration-300"
      :class="seleccionada ? 'bg-white text-[#A8329F]' : 'bg-[#A8329F] text-white'"
    >{{ lugar.tipo }}</span>
  </div>
</template>

<script>
export default {
  name: "LugarCard",
  // props: lo que me llega del padre -> <LugarCard :lugar="..." :seleccionada="..." />
  props: {
    lugar: { type: Object, required: true },
    seleccionada: { type: Boolean, default: false },
  },
  methods: {
    // $emit: aviso al padre (ListaLugares) con el evento "seleccionar" y le paso el id de este lugar
    seleccionarLugar() {
      this.$emit("seleccionar", this.lugar.id);
    },
  },
};
</script>

<style></style>
