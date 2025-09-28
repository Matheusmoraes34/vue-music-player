<template>
  <div id="app-container">
<main class="content">
  <h1>Músicas Curtidas</h1>
  <div class="track-list">
    <TrackItem 
      v-for="(track, index) in trackList" 
      :key="track.id" 
      :track="track" 
      :index="index"
      @play-track="handlePlayTrack"
    />
  </div>
</main>

    <footer class="music-player">
      <div class="player-content">
        <TrackInfo :track="currentTrack" />

        <div class="player-center">
          <PlayerControls @play-pause-toggled="handlePlayPauseToggle" />
          <ProgressBar :duration="currentTrack.duration" :isPlaying="isPlaying" />
        </div>

        <VolumeControl @volume-changed="handleVolumeChange" />
      </div>
    </footer>
  </div>
</template>

<script>
import TrackInfo from './components/TrackInfo.vue';
import PlayerControls from './components/PlayerControls.vue';
import ProgressBar from './components/ProgressBar.vue';
import VolumeControl from './components/VolumeControl.vue';

import TrackItem from './components/TrackItem.vue';

export default {
  components: {
    TrackInfo,
    PlayerControls,
    ProgressBar,
    VolumeControl,
    TrackItem 
  },
  data() {
    return {
      
      trackList: [
        {
          id: 1,
          title: 'Bohemian Rhapsody',
          artist: 'Queen',
          albumArt: 'https://w7.pngwing.com/pngs/608/349/png-transparent-rock-hand-gesture-illustration-rock-music-classic-rock-sign-of-the-horns-bar-poster-rock-rock-text-boxing-glove-hand.png ',
          duration: 355
        },
        {
          id: 2,
          title: 'Smells Like Teen Spirit',
          artist: 'Nirvana',
          albumArt: 'https://tse1.mm.bing.net/th/id/OIP.pEieAszeVlzPlUp5Rnas4AHaEK?rs=1&pid=ImgDetMain&o=7&rm=3',
          duration: 301
        },
        {
          id: 3,
          title: 'Billie Jean',
          artist: 'Michael Jackson',
          albumArt: 'https://www.nicepng.com/png/detail/411-4116309_michael-jackson-icon.png',
          duration: 294
        }
      ],
      
      currentTrack: null,
      isPlaying: false
    };
  },
  methods: {
    handlePlayPauseToggle(isPlayingState) {
      this.isPlaying = isPlayingState;
    },
    handleVolumeChange(newVolume) {
      console.log('O volume foi alterado para:', newVolume);
    },
   
    handlePlayTrack(track) {
      this.currentTrack = track;
      this.isPlaying = true; 
    }
  },

  created() {
    this.currentTrack = this.trackList[0];
  }
};
</script>

<style>

* {
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #121212;
  color: #fff;
  margin: 0;
}

#app-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

.content {
  flex-grow: 1;
  padding: 20px;
  padding-bottom: 110px;
}

.music-player {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 90px;
  background-color: #181818;
  border-top: 1px solid #282828;
  display: flex;
  align-items: center;
  padding: 0 16px;
}

.player-content {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.player-center {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 8px;
  max-width: 500px;
}
</style>