<template>
  <div class="track-info">
    <img :src="track.albumArt" alt="Capa do Álbum" class="album-art">
    <div class="track-details">
      <div class="track-title">{{ track.title }}</div>
      <div class="track-artist">{{ track.artist }}</div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    track: {
      type: Object,
      required: true
    }
  }
};
</script>

<style scoped>
/* "scoped" significa que este CSS só se aplica a este componente */
.track-info {
  display: flex;
  align-items: center;
  flex: 1; /* Ocupa 1/3 do espaço, como o placeholder */
  min-width: 180px;
}

.album-art {
  width: 56px;
  height: 56px;
  border-radius: 4px;
  margin-right: 12px;
}

.track-details {
  display: flex;
  flex-direction: column;
}

.track-title {
  font-size: 14px;
  font-weight: 500;
  color: #fff;
}

.track-artist {
  font-size: 12px;
  color: #b3b3b3;
}
</style>