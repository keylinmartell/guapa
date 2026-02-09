<template>
  <div class="map-container">
    <div ref="celestial" id="celestial-map"></div>
    
    <!-- Círculo azul que delimita el área visible del cielo -->
    <svg v-if="!focusConstellation" class="sky-boundary" viewBox="0 0 100 100">
      <circle 
        cx="50" 
        cy="50" 
        r="45" 
        fill="none"
        stroke="rgba(59, 130, 246, 0.7)" 
        stroke-width="0.8"
        stroke-dasharray="2,2"
      />
      <circle 
        cx="50" 
        cy="50" 
        r="45" 
        fill="rgba(59, 130, 246, 0.08)"
      />
    </svg>

    <div class="map-overlay glass">
      <h3>El cielo en {{ locationName }}</h3>
      <p>{{ formattedDate }} • {{ time }}</p>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref, watch } from 'vue'

const props = defineProps({
  lat: { type: Number, default: 22.4069 },
  lon: { type: Number, default: -79.9644 },
  locationName: { type: String, default: 'Santa Clara' },
  date: { type: String, default: '2026-01-06' },
  time: { type: String, default: '23:45' },
  focusConstellation: { type: String, default: null }
})

// Coordenadas del centro de las constelaciones (RA en grados, Dec en grados)
// Virgo: RA 13h = 195°, Dec -2°
// Acuario: RA 22.7h = 340.5°, Dec -10°
const constellationCoords = {
  'Acuario': [333.0, -10.0],  // Movido un poco a la izquierda (subiendo RA)
  'Virgo': [193.0, -2.0]       // Movido a la izquierda (subiendo RA)
}

const celestial = ref(null)

const formattedDate = (() => {
  const [year, month, day] = props.date.split('-').map(Number)
  return new Date(year, month - 1, day).toLocaleDateString('es-ES', {
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  })
})()

const isInitialized = ref(false)
let boundaryData = null

// Mapeo de nombres locales a códigos IAU
const IAU_MAP = {
  'Acuario': 'Aqr',
  'Virgo': 'Vir'
}

const drawMap = async () => {
  const Celestial = window.Celestial
  if (!Celestial) return

  try {
    const [year, month, day] = props.date.split('-').map(Number)
    const [hours, minutes] = props.time.split(':').map(Number)
    const dateObj = new Date(year, month - 1, day, hours, minutes)

    // Cargar datos de límites si no existen
    if (!boundaryData) {
      try {
        const response = await fetch('/data/constellations.bounds.json')
        boundaryData = await response.json()
      } catch (e) {
        console.error("Error cargando límites:", e)
      }
    }

    // Si ya está iniciado, solo actualizamos posición y resaltado
    if (isInitialized.value) {
      const coords = constellationCoords[props.focusConstellation]
      if (props.focusConstellation && coords) {
        updateHighlight()
        Celestial.animate([
          { param: 'center', value: [...coords, 0], duration: 2000 },
          { param: 'zoomlevel', value: 4, duration: 2000 }
        ])
      } else {
        updateHighlight()
        Celestial.animate([
          { param: 'zoomlevel', value: 1, duration: 1500 }
        ])
      }
      return
    }

    // Primera vez: Configurar y mostrar
    const config = {
      container: "celestial-map",
      projection: "stereographic",
      datapath: "/data/",
      culture: "en",
      date: dateObj,
      location: [props.lat, props.lon],
      follow: "zenith",
      interactive: false,
      controls: false,
      form: false,
      advanced: true, // Re-habilitado para animaciones y funciones avanzadas
      stars: { show: true, limit: 6, colors: true, names: false, style: { fill: "#ffffff", opacity: 1 } },
      constellations: {
        show: true,
        names: true,
        desig: false,
        lines: true,
        linestyle: { stroke: "#b8860b", width: 2, opacity: 1 },
        namestyle: { fill: "#fbbf24", align: "center", baseline: "middle", font: "14px Inter, sans-serif" },
        bounds: false
      },
      background: { fill: "#050510", opacity: 1, stroke: "none" },
      planets: { show: true, names: false },
      mw: { show: true, style: { fill: "#ffffff", opacity: 0.15 } }
    }

    // Capa de resaltado (se añade una vez)
    Celestial.add({
      type: "line",
      callback: function(error, json) {
        // Esta capa se gestiona manualmente con setData
      },
      redraw: function() {
        const data = Celestial.getData("highlight");
        if (!data || !data.features || data.features.length === 0) return;
        
        Celestial.container.selectAll(".highlight-layer").remove();
        Celestial.container.append("path")
          .datum(data)
          .attr("class", "highlight-layer")
          .attr("d", Celestial.path)
          .style("fill", "rgba(251, 191, 36, 0.25)")
          .style("stroke", "#fbbf24")
          .style("stroke-width", "3px")
          .style("filter", "drop-shadow(0 0 10px rgba(251, 191, 36, 0.6))")
          .style("pointer-events", "none");
      }
    });

    Celestial.display(config)
    isInitialized.value = true

    // Pequeño delay para asegurar que el motor está listo antes de la primera animación
    setTimeout(() => {
      if (props.focusConstellation) {
        updateHighlight()
        const coords = constellationCoords[props.focusConstellation]
        if (coords) {
          Celestial.animate([
            { param: 'center', value: [...coords, 0], duration: 1500 },
            { param: 'zoomlevel', value: 4, duration: 1500 }
          ])
        }
      }
    }, 1000)

  } catch (err) {
    console.error("Error in Celestial drawMap:", err)
  }
}

const updateHighlight = () => {
  const Celestial = window.Celestial
  if (!Celestial || !boundaryData) return

  const IAU_CODE = IAU_MAP[props.focusConstellation] || null
  const features = IAU_CODE ? boundaryData.features.filter(d => d.id === IAU_CODE) : []
  
  Celestial.setData({type: "FeatureCollection", features: features}, "highlight")
  Celestial.redraw()
}

onMounted(() => {
  drawMap()
})

// Observar cambios para actualizar el mapa
watch(() => [props.lat, props.lon], () => {
  // Si cambia la ubicación, sí necesitamos reiniciar el mapa completamente
  isInitialized.value = false
  drawMap()
})

watch(() => props.focusConstellation, () => {
  drawMap()
})
</script>

<style scoped>
.map-container {
  width: 100%;
  height: 100vh;
  position: relative;
  background: #050510;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

#celestial-map {
  width: 100%;
  height: 100%;
}

.sky-boundary {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 90%;
  height: 90%;
  max-width: 800px;
  max-height: 800px;
  pointer-events: none;
  z-index: 10;
}

.map-overlay {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  padding: 1.5rem 3rem;
  text-align: center;
  min-width: 300px;
}

h3 {
  color: var(--accent-color);
  margin-bottom: 0.5rem;
  font-size: 1.5rem;
}

p {
  color: #9ca3af;
  font-size: 1rem;
}

@media (max-width: 768px) {
  .map-overlay {
    bottom: 1rem;
    padding: 1rem 2rem;
    min-width: 80%;
  }
  
  h3 {
    font-size: 1.1rem;
  }
  
  p {
    font-size: 0.8rem;
  }
  
  .sky-boundary {
    width: 95%;
    height: 95%;
  }
}

/* Customizing d3-celestial canvas/svg */
:deep(canvas) {
  display: block;
  margin: 0 auto;
}
</style>
