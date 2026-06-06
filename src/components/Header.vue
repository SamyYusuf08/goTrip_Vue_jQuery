<script>
import Navigation from "./Navigation.vue";
import Hero from "./Hero.vue";

export default {
  name: "Header",
  components: {
    Navigation,
    Hero,
  },
};
</script>

<template>
  <div class="wrapper">
    <div class="container">
      <div class="header_block">
        <a class="logo" href="#!">GoTrip</a>
        <Navigation />
      </div>
      <Hero />
    </div>
  </div>
</template>

<style>
.wrapper {
  background:
    linear-gradient(132.05deg, #428e5f -17.38%, #112120 78.4%), #204434;
  min-height: 940px;

  position: relative;
  z-index: 0;
}

.wrapper::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 96px;

  background-image: url(../assets/images/header_bottom.svg);
  background-size: 100%;
  background-repeat: no-repeat;
  background-position: center;
  background-size: cover;
}

.header_block {
  padding-top: 50px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: relative;
  z-index: 1;
}

.header_block a {
  color: #fff;
}

.header_block .active::after {
  content: " ";
  display: block;
  width: 40px;
  height: 4px;
  background: #c4c4c4;
  border-radius: 10px;
  position: relative;
  top: 4px;
}

.header_block a:not(.active):not(.btn):not(.logo):hover::after {
  content: " ";
  display: block;
  width: inherit;
  height: 4px;
  background: #c4c4c4;
  border-radius: 10px;
  position: relative;
  top: 4px;
}

@media (min-width: 1400px) {
  /* .wrapper {
    min-height: 940px;
  } */
}

@media (max-width: 1100px) {
  .wrapper {
    min-height: 90vh;
  }
}
</style>
