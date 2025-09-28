<template>
  <div class="progress-bar-container">
    <span class="time-display">{{ formatTime(currentTime) }}</span>
    <div class="progress-track">
      <div class="progress-fill" :style="{ width: progressPercentage + '%' }"></div>
    </div>
    <span class="time-display">{{ formatTime(duration) }}</span>
  </div>
</template>

<script>
export default {
  props: {
    duration: { type: Number, required: true },
    isPlaying: { type: Boolean, required: true }
  },
  data() {
    return {
      currentTime: 0,
      intervalId: null
    };
  },
  computed: {
    // Propriedade computada para calcular a porcentagem da barra
    progressPercentage() {
      if (this.duration === 0) return 0;
      return (this.currentTime / this.duration) * 100;
    }
  },
  methods: {
    formatTime(seconds) {
      const minutes = Math.floor(seconds / 60);
      const remainingSeconds = Math.floor(seconds % 60);
      // Adiciona um zero à esquerda se os segundos forem menores que 10
      return `${minutes}:${remainingSeconds.toString().padStart(2, '0')}`;
    },
    startProgress() {
      // Evita criar múltiplos intervalos
      if (this.intervalId) clearInterval(this.intervalId);

      this.intervalId = setInterval(() => {
        if (this.currentTime < this.duration) {
          this.currentTime++;
        } else {
          // Para o contador quando a música "termina"
          clearInterval(this.intervalId);
        }
      }, 1000); // Incrementa 1 segundo a cada 1000ms
    },
    stopProgress() {
      clearInterval(this.intervalId);
    }
  },
  watch: {
    // Observador que reage a mudanças na prop isPlaying
    isPlaying(newValue) {
      if (newValue) {
        this.startProgress();
      } else {
        this.stopProgress();
      }
    }
  },
  beforeUnmount() {
    // Boa prática: limpa o intervalo se o componente for destruído
    clearInterval(this.intervalId);
  }
};
</script>

<style scoped>
.progress-bar-container {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
}

.time-display {
  font-size: 12px;
  color: #b3b3b3;
  min-width: 40px;
  text-align: center;
}

.progress-track {
  flex-grow: 1;
  height: 4px;
  background-color: #535353;
  border-radius: 2px;
  cursor: pointer;
}

.progress-fill {
  height: 100%;
  background-color: #fff;
  border-radius: 2px;
  transition: width 0.1s linear;
}

.progress-track:hover .progress-fill {
  background-color: #1db954; /* Cor do Spotify */
}
</style>