<template>
  <div class="volume-control">
    <button class="control-button">
      <i class="fa-solid" :class="volumeIcon"></i>
    </button>
    <div class="volume-slider-container">
      <input 
        type="range" 
        min="0" 
        max="100" 
        v-model="volumeLevel" 
        class="volume-slider"
        @input="onVolumeChange"
      >
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      volumeLevel: 80 // Volume inicial em 80%
    };
  },
  computed: {
    // Propriedade computada que retorna a classe do ícone certa
    volumeIcon() {
      if (this.volumeLevel == 0) {
        return 'fa-volume-xmark';
      }
      if (this.volumeLevel < 50) {
        return 'fa-volume-low';
      }
      return 'fa-volume-high';
    }
  },
  methods: {
    onVolumeChange() {
      // Emite o novo valor do volume para o componente pai
      this.$emit('volume-changed', this.volumeLevel);
    }
  }
};
</script>

<style scoped>
.volume-control {
  display: flex;
  align-items: center;
  justify-content: flex-end; /* Alinha à direita */
  flex: 1; /* Ocupa 1/3 do espaço */
  min-width: 180px;
  gap: 8px;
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

.volume-slider-container {
  width: 100px;
}

/* Estilização customizada para a barra de volume (slider) */
.volume-slider {
  -webkit-appearance: none; /* Remove o estilo padrão do Chrome/Safari */
  appearance: none;
  width: 100%;
  height: 4px;
  background: #535353;
  border-radius: 2px;
  outline: none;
  cursor: pointer;
}

/* Estiliza o "polegar" (a bolinha) do slider no Chrome/Safari */
.volume-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 12px;
  height: 12px;
  background: #fff;
  border-radius: 50%;
}
</style>