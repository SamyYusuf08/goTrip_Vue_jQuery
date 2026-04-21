<script>
import Navigation from './Navigation.vue';

export default{
    name: 'Footer',
    components: {
        Navigation,
  }
};

</script>

<template>
    <div class="footer_block">
        <a class="logo" href="#!">GoTrip</a>
        <Navigation/>
    </div>
</template>

<style scoped>

.footer_block {
    padding-top: 50px;
    padding-bottom: 50px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: relative;
    z-index: 1;
}


.footer_block .logo {
    color: #FF7C4E;
}

.footer_block .logo:hover, 
.footer_block a:hover {
    color: #d03704;
}

</style>