<script>
import DestSlider from "./Dest-Slider.vue";

export default {
  name: "Destinations",
  components: {
    DestSlider,
  },
};
</script>

<template>
  <section class="destination">
    <div class="dest_info">
      <p class="dest_badge">Choice Of</p>
      <h3 class="dest_title">Destinations</h3>
      <p class="dest_text">
        explore the beauty of god's earth in a beautiful forest and have fun
      </p>
      <button class="btn dest_btn" type="button">Exsplore Now</button>
    </div>

    <DestSlider />
  </section>
</template>

<style scoped>
.destination {
  display: flex;
  align-items: center;
  overflow-x: hidden;
  margin-left: 6%;
  padding-top: 100px;
  padding-bottom: 100px;
  min-height: 500px;
}

.dest_info {
  margin-top: -60px;
  position: relative;
}

.dest_badge {
  font-size: 25px;
  font-weight: 500;
}

.dest_title {
  font-size: 42px;
  font-weight: 500;
}

.dest_text {
  font-size: 19px;
  opacity: 0.5;
  width: 450px;
  margin-top: 20px;
}

.dest_btn {
  border-radius: 25px;
  font-weight: 500;
  font-size: 20px;
  padding: 20px 40px;
  margin-top: 50px;
}

@media (min-width: 1400px) {
  .destination {
    min-height: 400px;
  }

  .dest_badge {
    font-size: 30px;
  }

  .dest_title {
    font-size: 55px;
  }

  .dest_text {
    font-size: 25px;
  }
}

@media (max-width: 1100px) {
  .destination {
    padding-top: 60px;
    padding-bottom: 40px;
  }

  .dest_info {
    margin-top: 0;
  }

  .dest_badge {
    font-size: 22px;
  }

  .dest_title {
    font-size: 35px;
  }

  .dest_text {
    font-size: 17px;
    width: 25vw;
  }

  .dest_btn {
    font-weight: 400;
    font-size: 16px;
    padding: 2vh 3vw;
    margin-top: 4vh;
  }
}
</style>
