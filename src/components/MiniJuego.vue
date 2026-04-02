<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

const props = defineProps({
  tareas: {
    type: Array,
    required: true,
  },
  objetivo: {
    type: String,
    default: '',
  },
  tuvoTareas: {
    type: Boolean,
    default: false,
  },
  modoOscuro: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['objetivo-encontrado'])

const mensaje = ref('')
const estado = ref('')
const objetivo = ref('')
const sobreZona = ref(false)
let audioActivo = null

const sonidoIncorrecto = 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832814/INCORRECTO_emito3.mp3'
const sonidosAnimales = {
  aguila: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832604/aguila_zvof0e.mp3',
  alpaca: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832624/llama_d6jhlo.mp3',
  armadillo: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832604/armadillo_xjkmii.mp3',
  ballena: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832604/ballena_iuygsl.mp3',
  bufalo: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832605/bufalo_i88y8z.mp3',
  burro: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832606/burro_joyz8s.mp3',
  capibara: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832670/capibara_uf94qv.mp3',
  cangrejo: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832607/cangrejo_flt5tn.mp3',
  castor: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832609/castor_vycmu9.mp3',
  cebra: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832610/cebra_gxccfw.mp3',
  cocodrilo: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832611/cocodrilo_ugaiwy.mp3',
  conejo: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832613/conejo_jdlp8d.mp3',
  elefante: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832613/elefante_njm0u5.mp3',
  foca: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772833470/foca_m6rtqf.mp3',
  gato: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832616/gato_c2jmui.mp3',
  gorila: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832630/gorila_vsc5cy.mp3',
  hiena: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832616/hiena_ho04mn.mp3',
  jirafa: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832619/jirafa_yn9gym.mp3',
  koala: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772833334/koala_v4feeq.mp3',
  leon: [
    'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832620/leon_2_qw88ac.mp3',
    'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832620/leon_yuqgyj.mp3',
  ],
  'león': [
    'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832620/leon_2_qw88ac.mp3',
    'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832620/leon_yuqgyj.mp3',
  ],
  liebre: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832624/liebre_s92epq.mp3',
  loro: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832628/loro_jlonxp.mp3',
  lombriz: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832625/lombriz_klmiex.mp3',
  'lobo marino': 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772833470/foca_m6rtqf.mp3',
  mapache: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832633/mapache_eckfxr.mp3',
  mono: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832671/mono_ntznij.mp3',
  monito: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832671/mono_ntznij.mp3',
  nutria: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832653/nutria_ibdumn.mp3',
  oso: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832672/oso_prluwk.mp3',
  osito: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832634/osito_dw74q6.mp3',
  oveja: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832634/oveja_bhpbcf.mp3',
  patito: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832638/patito_vexwgb.mp3',
  perro: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832640/perro_u3mlmq.mp3',
  pez: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832642/pez_rkj1sm.mp3',
  pulpo: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832667/pulpo_e6sxtd.mp3',
  puercoespin: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832644/puercoespin_aykm8u.mp3',
  rana: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832648/rana_nfoppl.mp3',
  raton: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832648/raton_atowf7.mp3',
  serpiente: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832652/serpiente_tqmcfj.mp3',
  tapir: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832657/tapir_xyz1do.mp3',
  tigre: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832658/tigre_cwtxa4.mp3',
  vaca: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832661/vaca_w7ksmz.mp3',
  venado: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832662/venado_dyxkcn.mp3',
  zorro: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832665/zorro_pm6tf8.mp3',
  llama: 'https://res.cloudinary.com/dhgifjpkh/video/upload/v1772832624/llama_d6jhlo.mp3',
}

function reproducirSonido(url) {
  if (!url) return
  const fuente = Array.isArray(url) ? url[Math.floor(Math.random() * url.length)] : url
  if (audioActivo) {
    audioActivo.pause()
    audioActivo.currentTime = 0
  }
  const audio = new Audio(fuente)
  audioActivo = audio
  audio.currentTime = 0
  console.log(`MiniJuego: reproduciendo ${fuente}`)
  audio.play().catch(() => {})
}

function normalizarNombre(valor) {
  return String(valor || '')
    .trim()
    .toLowerCase()
}

const animalesDisponibles = computed(() => {
  const nombres = props.tareas.map((tarea) => tarea.animal).filter(Boolean)
  return Array.from(new Set(nombres))
})

const objetivoDisponible = computed(() => props.objetivo && animalesDisponibles.value.includes(props.objetivo))

function manejarSoltar(event) {
  event.preventDefault()
  sobreZona.value = false
  window.__miniJuegoSobreZona = false
  console.log('MiniJuego: drop recibido')
  if (!props.objetivo) return

  const data = event.dataTransfer.getData('application/json')
  const animalPlano = event.dataTransfer.getData('text/animal')
  const idPlano = event.dataTransfer.getData('text/plain')
  let animal

  if (data) {
    try {
      animal = JSON.parse(data).animal
    } catch (error) {
      animal = ''
    }
  }

  if (!animal && animalPlano) {
    animal = animalPlano
  }

  if (!animal && idPlano) {
    const tarea = props.tareas.find((item) => String(item.id) === String(idPlano))
    animal = tarea?.animal
  }

  procesarAnimal(animal)
}

function manejarArrastre(event) {
  event.preventDefault()
  event.dataTransfer.dropEffect = 'copy'
  console.log('MiniJuego: dragover')
}

function manejarEntrada(event) {
  event.preventDefault()
  sobreZona.value = true
  window.__miniJuegoSobreZona = true
  console.log('MiniJuego: dragenter')
}

function manejarSalida() {
  sobreZona.value = false
  window.__miniJuegoSobreZona = false
  console.log('MiniJuego: dragleave')
}

function procesarAnimal(animal) {
  const animalKey = normalizarNombre(animal)
  const objetivoKey = normalizarNombre(props.objetivo)

  if (!animalKey) {
    console.log('MiniJuego: animal no reconocido al soltar.')
    reproducirSonido(sonidoIncorrecto)
    mensaje.value = 'No pude reconocer ese animal. Intenta con otra tarjeta.'
    estado.value = 'error'
    return
  }

  if (animalKey === objetivoKey) {
    console.log(`MiniJuego: correcto (${animalKey})`)
    const sonido = sonidosAnimales[animalKey]
    if (!sonido) {
      console.log(`MiniJuego: sin sonido para ${animalKey}`)
    }
    reproducirSonido(sonido)
    mensaje.value = 'Lo encontraste !! buen trabajo'
    estado.value = 'success'
    emit('objetivo-encontrado')
  } else {
    console.log(`MiniJuego: incorrecto (${animalKey}) objetivo: ${objetivoKey}`)
    reproducirSonido(sonidoIncorrecto)
    mensaje.value = 'Ese no es, sigue buscando!'
    estado.value = 'error'
  }
}

function manejarDropGlobal(event) {
  if (!window.__miniJuegoSobreZona) return
  const detalle = event.detail || {}
  procesarAnimal(detalle.animal)
  window.__miniJuegoSobreZona = false
  sobreZona.value = false
}

onMounted(() => {
  window.__miniJuegoSobreZona = false
  window.addEventListener('mini-juego-drop', manejarDropGlobal)
})

onBeforeUnmount(() => {
  window.removeEventListener('mini-juego-drop', manejarDropGlobal)
})
</script>

<template>
  <section
    class="mini-game"
    :class="{ 'mini-game--dark': modoOscuro }"
    @dragover.prevent
    @drop.prevent.stop="manejarSoltar"
  >
    <img
      class="mini-game__kid"
      src="https://res.cloudinary.com/dhgifjpkh/image/upload/v1772819530/Disen%CC%83o_sin_ti%CC%81tulo_2_h2il95.png"
      alt="Niño buscando animales"
    />
    <div class="mini-game__overlay" @dragover.prevent @drop.prevent.stop="manejarSoltar">
      <div class="mini-game__text">
        <h2>Mini juego</h2>
        <p v-if="props.objetivo">
          Estoy buscando a <strong>{{ props.objetivo }}</strong>. ¿Lo has visto? Si lo ves, tráelo acá.
        </p>
        <p v-else>Si no ves al animal, crea una tarea para encontrar caras de animales.</p>
        <p v-if="props.objetivo && !objetivoDisponible">No lo veo... agrega tareas para encontrarlo.</p>
        <p v-if="!props.tareas.length && props.tuvoTareas">¡Perfecto, los encontraste a todos!</p>
      </div>

      <div
        class="mini-game__drop"
        :class="{ 'mini-game__drop--over': sobreZona }"
        @dragenter.self="manejarEntrada"
        @dragover.prevent="manejarArrastre"
        @dragleave.self="manejarSalida"
        @drop.prevent.stop="manejarSoltar"
      >
        <span>Arrastra aquí la cara del animal</span>
      </div>

      <p v-if="mensaje" class="mini-game__message" :class="`mini-game__message--${estado}`">
        {{ mensaje }}
      </p>
    </div>
  </section>
</template>

<style scoped>
.mini-game {
  border-radius: 18px;
  padding: 1rem;
  background: linear-gradient(135deg, #fef3c7 0%, #e0f2fe 50%, #dbeafe 100%);
  border: 1px solid #bae6fd;
  box-shadow: 0 12px 24px rgba(14, 116, 144, 0.08);
  position: relative;
  min-height: 100%;
  overflow: hidden;
}

.mini-game__kid {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center bottom;
  pointer-events: none;
}

.mini-game__overlay {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
  height: 100%;
}

.mini-game__text {
  background: rgba(255, 255, 255, 0.85);
  border-radius: 14px;
  padding: 0.6rem 0.7rem;
  box-shadow: 0 10px 22px rgba(15, 23, 42, 0.18);
  width: fit-content;
  max-width: 90%;
}

.mini-game__text h2 {
  margin: 0 0 0.2rem;
  font-size: 1.05rem;
  font-weight: 700;
  color: #0f172a;
}

.mini-game__text p {
  margin: 0;
  font-size: 0.95rem;
  color: #334155;
}

.mini-game__drop {
  border: 2px dashed #38bdf8;
  border-radius: 14px;
  padding: 0.8rem;
  text-align: center;
  font-size: 0.9rem;
  color: #0369a1;
  background: rgba(224, 242, 254, 0.75);
  align-self: flex-start;
  width: fit-content;
  max-width: 90%;
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.18);
  transition: transform 0.18s ease, box-shadow 0.18s ease, background 0.18s ease;
  position: relative;
  z-index: 2;
}

.mini-game__drop span {
  pointer-events: none;
}

.mini-game__drop--over {
  transform: translateY(-2px) scale(1.01);
  background: rgba(191, 219, 254, 0.9);
  box-shadow: 0 16px 28px rgba(15, 23, 42, 0.22);
}

.mini-game__message {
  margin: 0;
  font-size: 0.9rem;
  font-weight: 600;
  padding: 0.45rem 0.65rem;
  border-radius: 999px;
  width: fit-content;
  align-self: flex-start;
}

.mini-game__message--success {
  background: rgba(220, 252, 231, 0.92);
  color: #166534;
}

.mini-game__message--error {
  background: rgba(254, 226, 226, 0.92);
  color: #991b1b;
}

.mini-game__message--info {
  background: rgba(59, 130, 246, 0.15);
  color: #1d4ed8;
}

.mini-game--dark {
  background: linear-gradient(135deg, #0f172a 0%, #1f2937 50%, #0c4a6e 100%);
  border-color: #155e75;
  box-shadow: 0 12px 24px rgba(2, 6, 23, 0.35);
}

.mini-game--dark .mini-game__text h2,
.mini-game--dark .mini-game__text p {
  color: #e2e8f0;
}

.mini-game--dark .mini-game__text {
  background: rgba(15, 23, 42, 0.75);
  box-shadow: 0 12px 24px rgba(2, 6, 23, 0.35);
}

.mini-game--dark .mini-game__drop {
  border-color: #67e8f9;
  color: #a5f3fc;
  background: rgba(8, 47, 73, 0.45);
}

.mini-game--dark .mini-game__drop--over {
  background: rgba(14, 116, 144, 0.55);
}


.mini-game--dark .mini-game__message--success {
  background: rgba(22, 101, 52, 0.25);
  color: #bbf7d0;
}

.mini-game--dark .mini-game__message--error {
  background: rgba(127, 29, 29, 0.25);
  color: #fecaca;
}

.mini-game--dark .mini-game__message--info {
  background: rgba(59, 130, 246, 0.2);
  color: #bfdbfe;
}

@media (max-width: 720px) {
  .mini-game {
    min-height: 360px;
  }

  .mini-game__kid {
    object-position: center top;
  }
}
</style>
