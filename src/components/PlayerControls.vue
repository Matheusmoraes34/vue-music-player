<template>
  <div class="player-controls">
    <button class="control-button">
      <i class="fa-solid fa-shuffle"></i>
    </button>
    <button class="control-button">
      <i class="fa-solid fa-backward-step"></i>
    </button>
    <button class="control-button play-pause-btn" @click="togglePlayPause">
      <i v-if="isPlaying" class="fa-solid fa-pause"></i>
      <i v-else class="fa-solid fa-play"></i>
    </button>
    <button class="control-button">
      <i class="fa-solid fa-forward-step"></i>
    </button>
    <button class="control-button">
      <i class="fa-solid fa-repeat"></i>
    </button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      // Estado interno para controlar qual ícone (play/pause) é exibido
      isPlaying: false
    };
  },
  methods: {
    togglePlayPause() {
      // 1. Muda o estado local para trocar o ícone
      this.isPlaying = !this.isPlaying;
      // 2. Emite um evento para o componente pai (App.vue) avisando da ação
      this.$emit('play-pause-toggled', this.isPlaying);
    }
  }
};
</script>

<style scoped>
.player-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  flex: 1; /* Ocupa 1/3 do espaço */
}

.control-button {
  background: none;
  border: none;
  color: #b3b3b3;
  font-size: 16px;
  cursor: pointer;
  transition: color 0.2s ease;
}

.control-button:hover {
  color: #fff;
}

.play-pause-btn {
  background-color: #fff;
  color: #000;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  font-size: 14px;
  display: flex;
  justify-content: center;
  align-items: center;
  transition: transform 0.2s ease;
}

.play-pause-btn:hover {
  transform: scale(1.1);
  color: #000;
}
</style>