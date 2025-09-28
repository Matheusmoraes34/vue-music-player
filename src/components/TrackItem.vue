<template>
  <div class="track-item" @click="playTrack">
    <div class="track-number">{{ index + 1 }}</div>
    <div class="track-info-main">
      <img :src="track.albumArt" class="track-album-art">
      <div>
        <div class="track-title">{{ track.title }}</div>
        <div class="track-artist">{{ track.artist }}</div>
      </div>
    </div>
    <div class="track-duration">{{ formatTime(track.duration) }}</div>
  </div>
</template>

<script>
export default {
  props: {
    track: { type: Object, required: true },
    index: { type: Number, required: true }
  },
  methods: {
    playTrack() {
      // Avisa o App.vue que esta música foi clicada
      this.$emit('play-track', this.track);
    },
    formatTime(seconds) {
      const minutes = Math.floor(seconds / 60);
      const remainingSeconds = Math.floor(seconds % 60);
      return `${minutes}:${remainingSeconds.toString().padStart(2, '0')}`;
    }
  }
};
</script>

<style scoped>
.track-item {
  display: flex;
  align-items: center;
  padding: 10px;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}
.track-item:hover {
  background-color: rgba(255, 255, 255, 0.1);
}
.track-number {
  color: #b3b3b3;
  width: 30px;
  text-align: center;
  margin-right: 15px;
}
.track-info-main {
  flex-grow: 1;
  display: flex;
  align-items: center;
  gap: 15px;
}
.track-album-art {
  width: 40px;
  height: 40px;
  border-radius: 4px;
}
.track-title {
  color: #fff;
  font-weight: 500;
}
.track-artist {
  color: #b3b3b3;
  font-size: 14px;
}
.track-duration {
  color: #b3b3b3;
  font-size: 14px;
}
</style>