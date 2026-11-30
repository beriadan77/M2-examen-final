# Mapa GTA VI

App hecha con **Vue** que muestra el mapa del estado de Leonida de GTA VI y, a la derecha, una lista de lugares en cards que se puede filtrar. Los lugares fueron tomados del juego, sus descripciones, de páginas de creadores de contenido y un poco de creatividad.

No usamos ni Pinia ni router ni base de datos. Los lugares son un array de objetos dentro de la vista.

### **Qué tiene el proyecto**

```
src/
├── main.js                  //monta la app
├── style.css                // solo para tailwind
├── App.vue                  // navbar (no funcional por ahora) + vista del mapa + footer
├── views/
│   └── Mapa.vue             // el mapa y el array de lugares
├── components/
│   ├── ListaLugares.vue     // el dropdown para filtrar y la lista de cards
│   └── LugarCard.vue        // una card con la info de un lugar
├── gta6logo.png
└── gta6map.webp
```

- **Mapa.vue**: es la vista. El mapa ocupa todo el alto de la pantalla y la imagen va al doble de ancho dentro de una caja con scroll, así se "simula" el zoom. Aquí está el array `lugares` y se lo paso a `ListaLugares` por props.
- **ListaLugares.vue**: tiene un `<select>` con `v-model` para elegir el tipo de lugar (playa, ciudad, negocio, naturaleza o todos). Con una `computed` saco los lugares filtrados. También guarda qué card está seleccionada. (Lee más abajo el TODO).
- **LugarCard.vue**: pinta un lugar (emoji, nombre, zona, descripción y tipo). Si haces clic se selecciona y se invierte el color: fondo magenta y letra blanca. Si vuelves a clicar, se deselecciona.
- **Diseño**: Tailwind v3 con los colores sacados del logo, magenta(y magenta más oscuro para que el texto blanco tenga buen contraste) y naranja. Estos colores ya venían del examen M1.

### **TODO**
- Marcar los lugares en el mapa con un emoji o un pin (cada lugar con su posición `x` / `y` en %).
- Que al seleccionar una card, el mapa haga scroll hasta ese lugar y se resalte su marca.
- Que los enlaces del navbar (Mapa, Consejos, Sobre nosotros, Contacto) lleven a algún sitio, por ejemplo con Vue Router.
- Filtrar por ejemplo también por zona, o buscar por nombre con un input.
- Botones de zoom (+ / -) en lugar de tener el mapa siempre al doble.
- Mejorar la vista en móvil (ahora las cards quedan debajo del mapa).
- Más adelante: sacar los lugares de un backend con Express y MySQL en lugar del array!
