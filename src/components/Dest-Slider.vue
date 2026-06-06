<script>
export default {
  name: "DestSlider",

  data() {
    return {
      currentIndex: 1,

      slides: [
        new URL("../assets/images/dest_sky.svg", import.meta.url).href,
        new URL("../assets/images/dest_forest1.svg", import.meta.url).href,
        new URL("../assets/images/dest_way1.svg", import.meta.url).href,
        new URL("../assets/images/dest_mountain1.svg", import.meta.url).href,
        new URL("../assets/images/dest_seaPath.svg", import.meta.url).href,
        new URL("../assets/images/dest_manBridge.svg", import.meta.url).href,
      ],
    };
  },

  //   computed: {
  //     trackStyle() {
  //       return {
  //         transform: `translateX(calc(50% - ${this.currentIndex * 355 + 190}px))`,
  //       };
  //     },
  //   },
  computed: {
    trackStyle() {
      const slideWidth = window.innerWidth <= 1100 ? 225 : 355;
      const offset = window.innerWidth <= 1100 ? 140 : 190; // при необходимости подберите

      return {
        transform: `translateX(calc(50% - ${this.currentIndex * slideWidth + offset}px))`,
      };
    },
  },

  methods: {
    nextSlide() {
      if (this.currentIndex < this.slides.length - 1) {
        this.currentIndex++;
      }
    },

    prevSlide() {
      if (this.currentIndex > 0) {
        this.currentIndex--;
      }
    },
  },
};
</script>

<template>
  <div class="dest_slider">
    <img
      class="slider_prew"
      src="../assets/images/arrow_leftRound.svg"
      alt=""
      @click="prevSlide"
    />

    <div class="slider_viewport">
      <div class="slider_track" :style="trackStyle">
        <div
          v-for="(slide, index) in slides"
          :key="index"
          class="slide"
          :class="{ active: index === currentIndex }"
        >
          <img :src="slide" class="slider_item" />
        </div>
      </div>
    </div>

    <img
      class="slider_next"
      src="../assets/images/arrow_rightRound.svg"
      alt=""
      @click="nextSlide"
    />
  </div>
</template>

<style scoped>
.dest_slider {
  position: relative;
  width: 100%;
}

.slider_viewport {
  overflow: hidden;
  width: 100%;
}

.slider_track {
  display: flex;
  align-items: center;
  gap: 20px;
  transition: transform 0.7s ease;
}

.slide {
  flex-shrink: 0;
}

.slider_item {
  width: 335px;
  border-radius: 35px;
  transition: all 0.7s ease;
  opacity: 0.5;
}

.active .slider_item {
  width: 380px;
  opacity: 1;
}

.slider_prew,
.slider_next {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  cursor: pointer;
  z-index: 10;
}

.slider_prew {
  left: 0;
}

.slider_next {
  right: 0;
}

/* adaptive */
@media (min-width: 1400px) {
  .slider_next {
    right: 10vw;
  }
}

@media (max-width: 1100px) {
  .slider_track {
    gap: 10px;
  }

  .slider_item {
    width: 225px;
    border-radius: 25px;
  }

  .active .slider_item {
    width: 280px;
    opacity: 1;
  }

  .slider_prew,
  .slider_next {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    cursor: pointer;
    z-index: 10;
  }

  .slider_prew,
  .slider_next {
    height: 5vw;
  }

  .slider_next {
    right: 2vw;
  }
}
</style>
