<script setup>
defineProps({
  tarea: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['toggle-completada', 'eliminar-tarea'])

</script>

<template>
  <article class="task-card">
    <img class="task-card__icon" :src="tarea.icono" alt="" />
    <div class="task-card__content">
      <h3 :class="{ tachado: tarea.completada }">{{ tarea.titulo }}</h3>
      <p :class="{ tachado: tarea.completada }">Responsable: {{ tarea.responsable }}</p>
      <span class="task-card__priority" :class="`task-card__priority--${tarea.prioridad.toLowerCase()}`">
        Prioridad: {{ tarea.prioridad }}
      </span>
    </div>

    <div class="task-card__actions">
      <button type="button" class="task-card__button" @click="emit('toggle-completada', tarea.id)">
        {{ tarea.completada ? 'Reabrir' : 'Completar' }}
      </button>
      <button type="button" class="task-card__delete" aria-label="Eliminar tarea" @click="emit('eliminar-tarea', tarea.id)">
        🗑️
      </button>
    </div>
  </article>
</template>

<style scoped>
.task-card {
  padding: 0.9rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  border-radius: 14px;
  border: 1px solid #e2e8f0;
  box-shadow: 0 6px 16px rgba(15, 23, 42, 0.06);
  position: relative;
  overflow: hidden;
}

.task-card__icon {
  width: 72px;
  height: 72px;
  object-fit: contain;
  flex-shrink: 0;
  animation: floatIcon 4s ease-in-out infinite;
  transition: transform 0.2s ease;
}

.task-item:hover .task-card__icon {
  transform: scale(1.06) rotate(-2deg);
}

.task-card__content h3 {
  margin: 0;
  font-size: 0.98rem;
  font-weight: 700;
  color: #0f172a;
}

.task-card__content p {
  margin: 0.25rem 0 0;
  font-size: 0.9rem;
  color: #334155;
}

.task-card__priority {
  display: inline-block;
  margin-top: 0.45rem;
  padding: 0.2rem 0.52rem;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 700;
}

.task-card__priority--alta {
  background: #fee2e2;
  color: #b91c1c;
}

.task-card__priority--media {
  background: #fef3c7;
  color: #a16207;
}

.task-card__priority--baja {
  background: #dcfce7;
  color: #166534;
}

.task-card__button {
  border: none;
  border-radius: 10px;
  padding: 0.5rem 0.76rem;
  background: linear-gradient(135deg, #2563eb 0%, #06b6d4 100%);
  color: #fff;
  font-size: 0.83rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease, filter 0.18s ease;
}

.task-card__button:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 18px rgba(37, 99, 235, 0.25);
}

.task-card__button:active {
  transform: translateY(0) scale(0.98);
}

.task-card__actions {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.task-card__delete {
  border: none;
  border-radius: 10px;
  width: 36px;
  height: 34px;
  display: grid;
  place-items: center;
  background: linear-gradient(135deg, #ef4444 0%, #f97316 100%);
  color: #fff;
  font-size: 0.95rem;
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease, filter 0.18s ease;
}

.task-card__delete:hover {
  filter: brightness(1.06);
  transform: translateY(-1px);
  box-shadow: 0 10px 18px rgba(239, 68, 68, 0.25);
}

.task-card__delete:active {
  transform: translateY(0) scale(0.98);
}

@keyframes floatIcon {
  0% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-4px);
  }
  100% {
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .task-card__icon {
    animation: none;
  }
}

:global([data-theme='dark']) .task-card {
  border-color: rgba(148, 163, 184, 0.25);
  box-shadow: 0 6px 16px rgba(2, 6, 23, 0.35);
}

:global([data-theme='dark']) .task-card__content h3,
:global([data-theme='dark']) .task-card__content p {
  color: #f1f5f9;
}

:global([data-theme='dark']) .task-card__priority--alta {
  background: rgba(254, 205, 211, 0.2);
  color: #fecdd3;
}

:global([data-theme='dark']) .task-card__priority--media {
  background: rgba(254, 240, 138, 0.2);
  color: #fef08a;
}

:global([data-theme='dark']) .task-card__priority--baja {
  background: rgba(191, 219, 254, 0.2);
  color: #bfdbfe;
}

:global([data-theme='dark']) .task-card__delete {
  background: linear-gradient(135deg, #b91c1c 0%, #c2410c 100%);
}

.tachado {
  text-decoration: line-through;
  opacity: 0.7;
}

@media (max-width: 620px) {
  .task-card {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
