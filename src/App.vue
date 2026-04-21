<script>
import Header from './components/Header.vue';
import Destinations from './components/Destinations.vue';
import AboutUs from './components/AboutUs.vue';
import Explore from './components/Explore.vue';
import Subscribe from './components/Subscribe.vue';
import Footer from './components/Footer.vue';

export default{
  name: "App-GoTrip",
  components: {
    Header, 
    Destinations,
    AboutUs,
    Explore,
    Subscribe,
    Footer

  }
};

</script>

<template>
  <header>
    <Header/>
  </header>
  <main>
    <Destinations/>
    
    <div class="container">
      <AboutUs/>
      <Explore/>
      <Subscribe/>
      <footer>
      <Footer/> </footer>
    </div>
  </main>

</template>

<style>

</style>
