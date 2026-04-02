<script setup>
import { computed, onMounted, ref, watch } from 'vue'
import FormularioTarea from './components/FormularioTarea.vue'
import ListaTareas from './components/ListaTareas.vue'
import MiniJuego from './components/MiniJuego.vue'

const catalogoAnimales = [
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813795/46_nig5xv.png', animal: 'armadillo' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813792/1_tvbme8.png', animal: 'oso' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813791/47_mcyf0f.png', animal: 'bufalo' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813791/45_xqoywv.png', animal: 'gorila' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813791/3_wmwk3r.png', animal: 'mapache' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813791/50_whecia.png', animal: 'capibara' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813791/2_dbbvjs.png', animal: 'patito' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813790/44_gu5hit.png', animal: 'cocodrilo' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813790/40_svt74n.png', animal: 'raton' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813789/7_nqmstm.png', animal: 'leon' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813789/5_dvuu7n.png', animal: 'nutria' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813789/41_rjnhmu.png', animal: 'tigre' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813788/43_bi0rvm.png', animal: 'leon' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813788/42_m5vxmc.png', animal: 'castor' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813788/4_sfzewo.png', animal: 'tapir' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813788/19_u0r2f4.png', animal: 'jirafa' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813787/27_nozbdn.png', animal: 'lobo marino' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813787/31_qjfzt8.png', animal: 'cocodrilo' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813787/25_rnjxar.png', animal: 'osito' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813787/24_vb27nt.png', animal: 'burro' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813787/30_ddckeb.png', animal: 'aguila' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813786/36_d9jlp0.png', animal: 'ballena' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813786/18_drhkjb.png', animal: 'conejo' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813786/26_oq8htf.png', animal: 'lombriz' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813785/32_acfupx.png', animal: 'cangrejo' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813785/33_jo56uz.png', animal: 'pulpo' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813785/37_kbj2xq.png', animal: 'mapache' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813785/22_awgign.png', animal: 'tigre' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813784/34_rxx2vs.png', animal: 'pez' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813782/20_cu3by5.png', animal: 'rana' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813781/35_gdacqb.png', animal: 'serpiente' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813781/10_rmhtkv.png', animal: 'mono' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813781/21_bn6c2g.png', animal: 'koala' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813781/38_v4mm4m.png', animal: 'venado' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813781/11_pj7qln.png', animal: 'perro' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813781/39_haqfms.png', animal: 'liebre' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813780/28_epzjdt.png', animal: 'llama' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813780/13_gogzfy.png', animal: 'oveja' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813780/16_kgw9cg.png', animal: 'puercoespin' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813780/12_alyixy.png', animal: 'vaca' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813780/17_qskxkj.png', animal: 'gato' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813780/9_eed778.png', animal: 'mono' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813779/49_bteyd8.png', animal: 'loro' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813779/29_lxcbdt.png', animal: 'cebra' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813779/8_wasfqv.png', animal: 'elefante' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813779/15_zwxhmi.png', animal: 'zorro' },
  { icono: 'https://res.cloudinary.com/dhgifjpkh/image/upload/v1772813779/48_sxlzbx.png', animal: 'hiena' },
]

const nombresCatalogo = Array.from(new Set(catalogoAnimales.map((item) => item.animal)))

function elegirObjetivo(excluir) {
  if (!nombresCatalogo.length) return ''
  if (nombresCatalogo.length === 1) return nombresCatalogo[0]

  let nuevo = nombresCatalogo[Math.floor(Math.random() * nombresCatalogo.length)]
  while (nuevo === excluir) {
    nuevo = nombresCatalogo[Math.floor(Math.random() * nombresCatalogo.length)]
  }
  return nuevo
}

function crearPool() {
  return shuffleArray(catalogoAnimales)
}

let poolAnimales = crearPool()

function sacarDePool(excluir) {
  if (!poolAnimales.length) {
    poolAnimales = crearPool()
  }

  if (excluir) {
    const indice = poolAnimales.findIndex((item) => item.animal !== excluir)
    if (indice >= 0) {
      const [seleccionado] = poolAnimales.splice(indice, 1)
      return seleccionado
    }
  }

  return poolAnimales.shift()
}

function sacarForzado(nombre) {
  if (!poolAnimales.length) {
    poolAnimales = crearPool()
  }

  let indice = poolAnimales.findIndex((item) => item.animal === nombre)
  if (indice < 0) {
    poolAnimales = crearPool()
    indice = poolAnimales.findIndex((item) => item.animal === nombre)
  }

  if (indice < 0) {
    return poolAnimales.shift()
  }

  const [seleccionado] = poolAnimales.splice(indice, 1)
  return seleccionado
}

function shuffleArray(array) {
  const arr = [...array]
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[arr[i], arr[j]] = [arr[j], arr[i]]
  }
  return arr
}

const objetivo = ref(elegirObjetivo())
const contadorSinObjetivo = ref(0)
const haEncontradoPrimero = ref(false)
const totalHistorico = ref(0)

function elegirObjetivoDisponible(excluir) {
  const disponibles = Array.from(new Set(tareas.value.map((item) => item.animal))).filter(Boolean)
  if (!disponibles.length) return ''
  if (disponibles.length === 1) return disponibles[0]

  const excluirKey = String(excluir || '').trim().toLowerCase()
  let nuevo = disponibles[Math.floor(Math.random() * disponibles.length)]
  while (String(nuevo).trim().toLowerCase() === excluirKey) {
    nuevo = disponibles[Math.floor(Math.random() * disponibles.length)]
  }
  return nuevo
}

const tareas = ref([])

const siguienteId = ref(1)

const total = computed(() => tareas.value.length)
const completadas = computed(() => tareas.value.filter((tarea) => tarea.completada).length)
const pendientes = computed(() => total.value - completadas.value)
const modoOscuro = ref(false)

onMounted(() => {
  const preferenciaGuardada = localStorage.getItem('modo-oscuro')
  modoOscuro.value = preferenciaGuardada === 'true'
  document.documentElement.setAttribute('data-theme', modoOscuro.value ? 'dark' : 'light')
})

watch(modoOscuro, (valor) => {
  document.documentElement.setAttribute('data-theme', valor ? 'dark' : 'light')
  localStorage.setItem('modo-oscuro', String(valor))
})

function agregarTarea(nuevaTarea) {
  const objetivoActual = objetivo.value
  const objetivoEnLista = objetivoActual ? tareas.value.some((item) => item.animal === objetivoActual) : false
  let animalAsignado

  if (haEncontradoPrimero.value) {
    animalAsignado = sacarDePool()
  } else if (objetivoActual && !objetivoEnLista) {
    if (contadorSinObjetivo.value >= 10) {
      animalAsignado = sacarForzado(objetivoActual)
      contadorSinObjetivo.value = 0
    } else if (contadorSinObjetivo.value < 5) {
      animalAsignado = sacarDePool(objetivoActual)
      contadorSinObjetivo.value += 1
    } else {
      animalAsignado = sacarDePool()
      contadorSinObjetivo.value += animalAsignado.animal === objetivoActual ? 0 : 1
    }
  } else {
    animalAsignado = sacarDePool()
    contadorSinObjetivo.value = 0
  }

  tareas.value.push({
    id: siguienteId.value++,
    ...nuevaTarea,
    completada: false,
    ...animalAsignado,
  })

  totalHistorico.value += 1

  if (haEncontradoPrimero.value && !objetivoEnLista) {
    objetivo.value = elegirObjetivoDisponible(objetivoActual)
  }
}

function manejarObjetivoEncontrado() {
  const anterior = objetivo.value
  haEncontradoPrimero.value = true
  contadorSinObjetivo.value = 0
  objetivo.value = elegirObjetivoDisponible(anterior)
}

function toggleCompletada(idTarea) {
  const tarea = tareas.value.find((item) => item.id === idTarea)
  if (!tarea) return
  tarea.completada = !tarea.completada
}

function moverTarea({ idOrigen, idDestino }) {
  const indiceOrigen = tareas.value.findIndex((item) => item.id === idOrigen)
  if (indiceOrigen < 0) return

  const [tareaMovida] = tareas.value.splice(indiceOrigen, 1)

  if (idDestino === null) {
    tareas.value.push(tareaMovida)
    return
  }

  let indiceDestino = tareas.value.findIndex((item) => item.id === idDestino)

  if (indiceDestino < 0) {
    tareas.value.push(tareaMovida)
    return
  }

  tareas.value.splice(indiceDestino, 0, tareaMovida)
}

function eliminarTarea(idTarea) {
  tareas.value = tareas.value.filter((item) => item.id !== idTarea)
}

function toggleModoOscuro() {
  modoOscuro.value = !modoOscuro.value
}
</script>

<template>
  <main class="dashboard" :class="{ 'dashboard--dark': modoOscuro }">
    <div class="dashboard__main">
      <header class="dashboard__header">
      <div class="dashboard__header-top">
        <p class="dashboard__eyebrow">Proyecto 2</p>
        <button type="button" class="theme-toggle" @click="toggleModoOscuro">
          {{ modoOscuro ? '☀️ Modo claro' : '🌙 Modo oscuro' }}
        </button>
      </div>
      <h1>Dashboard de Tareas</h1>
      <p class="dashboard__subtitle">Organiza tu flujo con un tablero moderno, claro y lleno de color.</p>
      </header>

      <section class="dashboard__stats">
      <article class="stat-card stat-card--total">
        <h2>Total</h2>
        <p><span :key="total" class="stat-card__value">{{ total }}</span></p>
      </article>
      <article class="stat-card stat-card--ok">
        <h2>Completadas</h2>
        <p><span :key="completadas" class="stat-card__value">{{ completadas }}</span></p>
      </article>
      <article class="stat-card stat-card--pending">
        <h2>Pendientes</h2>
        <p><span :key="pendientes" class="stat-card__value">{{ pendientes }}</span></p>
      </article>
      </section>

      <FormularioTarea :modo-oscuro="modoOscuro" @nueva-tarea="agregarTarea" />
      <ListaTareas
        :tareas="tareas"
        @toggle-completada="toggleCompletada"
        @mover-tarea="moverTarea"
        @eliminar-tarea="eliminarTarea"
      />
    </div>
    <MiniJuego
      class="dashboard__aside"
      :tareas="tareas"
      :objetivo="objetivo"
      :tuvo-tareas="totalHistorico > 0"
      :modo-oscuro="modoOscuro"
      @objetivo-encontrado="manejarObjetivoEncontrado"
    />
  </main>
</template>

<style scoped>
.dashboard {
  width: 100%;
  position: relative;
}

.dashboard__main {
  display: grid;
  gap: 1.25rem;
}

.dashboard__aside {
  margin-top: 1.25rem;
}

@media (min-width: 1100px) {
  .dashboard__aside {
    position: fixed;
    top: 1.25rem;
    right: 1.25rem;
    width: 360px;
    height: calc(100vh - 2.5rem);
    margin-top: 0;
  }

  .dashboard__aside .mini-game {
    height: 100%;
  }
}

.dashboard__header {
  position: relative;
  overflow: hidden;
  border-radius: 18px;
  padding: 1.2rem 1.25rem;
  background: linear-gradient(135deg, rgba(49, 46, 129, 0.5) 0%, rgba(124, 58, 237, 0.45) 45%, rgba(236, 72, 153, 0.45) 100%), url('/img/secciones/dashboard.jpg');
  background-size: auto 80%;
  background-position: center center;
  background-repeat: no-repeat;
  color: #fff;
}

.dashboard__header-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.8rem;
}

.dashboard__eyebrow {
  margin: 0;
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  opacity: 0.9;
}

.dashboard__header h1 {
  margin: 0.2rem 0 0;
  font-size: 1.9rem;
  font-weight: 700;
}

.dashboard__subtitle {
  margin: 0.4rem 0 0;
  font-size: 0.95rem;
  color: rgba(255, 255, 255, 0.92);
}

.theme-toggle {
  border: 1px solid rgba(255, 255, 255, 0.45);
  border-radius: 999px;
  padding: 0.35rem 0.7rem;
  background: rgba(255, 255, 255, 0.18);
  color: #fff;
  font-size: 0.82rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease, background 0.18s ease;
}

.theme-toggle:hover {
  background: rgba(255, 255, 255, 0.28);
  transform: translateY(-1px);
  box-shadow: 0 8px 16px rgba(15, 23, 42, 0.18);
}

.theme-toggle:active {
  transform: translateY(0) scale(0.98);
}

.dashboard__stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 0.9rem;
}

.dashboard__board {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 340px);
  gap: 1rem;
  align-items: start;
}

.stat-card {
  border: 1px solid rgba(255, 255, 255, 0.65);
  border-radius: 14px;
  padding: 0.9rem;
  box-shadow: 0 10px 25px rgba(15, 23, 42, 0.08);
}

.stat-card h2 {
  margin: 0;
  font-size: 0.9rem;
  color: rgba(15, 23, 42, 0.7);
}

.stat-card p {
  margin: 0.3rem 0 0;
  font-size: 1.6rem;
  font-weight: 700;
  color: #0f172a;
}

.stat-card__value {
  display: inline-block;
  animation: popCount 320ms ease;
}

@keyframes popCount {
  0% {
    transform: scale(0.92);
    opacity: 0.7;
  }
  60% {
    transform: scale(1.12);
    opacity: 1;
  }
  100% {
    transform: scale(1);
  }
}

@media (prefers-reduced-motion: reduce) {
  .stat-card__value {
    animation: none;
  }
}

.stat-card--total {
  background: url('/img/secciones/total.png');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

.stat-card--ok {
  background: url('/img/secciones/completadas.png');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

.stat-card--pending {
  background: url('/img/secciones/pendientes.png');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

.dashboard--dark .dashboard__header {
  background: linear-gradient(135deg, #111827 0%, #312e81 45%, #831843 100%);
}

.dashboard--dark .stat-card {
  border-color: rgba(148, 163, 184, 0.2);
  box-shadow: 0 10px 22px rgba(2, 6, 23, 0.35);
}

.dashboard--dark .stat-card h2,
.dashboard--dark .stat-card p {
  color: #e2e8f0;
}

.dashboard--dark .stat-card--total {
  background: url('/img/secciones/total.png');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

.dashboard--dark .stat-card--ok {
  background: url('/img/secciones/completadas.png');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

.dashboard--dark .stat-card--pending {
  background: url('/img/secciones/pendientes.png');
  background-size: 50% auto;
  background-position: right center;
  background-repeat: no-repeat;
}

@media (max-width: 1160px) {
  .dashboard {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 720px) {
  .dashboard__header {
    padding: 1rem;
  }

  .dashboard__header-top {
    align-items: flex-start;
    flex-direction: column;
  }

  .dashboard__header h1 {
    font-size: 1.55rem;
  }

  .dashboard__stats {
    grid-template-columns: 1fr;
  }
}
</style>
