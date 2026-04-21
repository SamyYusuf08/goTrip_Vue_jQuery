<script>
    export default{
    name: "Slider",
};
    // src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js" ;
    // src="https://ajax.googleapis.com/ajax/libs/bootstrap/5.3.3/js/bootstrap.min.js"   
    // src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.7.1/jquery.min.js" integrity="sha512-MXe5EK5gyK+fbhwQy/dukwz9fw71HZcsM4KsyDBDTvMyjymkiO0M5qqU0lF4vqLI4VnKf1+DIKf1GM6RFkO8PA==" crossorigin="anonymous" referrerpolicy="no-referrer" ;
    // src="https://cdnjs.cloudflare.com/ajax/libs/OwlCarousel2/2.3.4/owl.carousel.min.js" integrity="sha512-bPs7Ae6pVvhOSiIcyUClR7/q2OAsRiovw4vAkX+zJbw3ShAeeqezq50RIIcIURq7Oa20rW2n2q+fyXBNcU9lrw==" crossorigin="anonymous" referrerpolicy="no-referrer";
</script>

<template>
    <!-- <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/OwlCarousel2/2.3.4/assets/owl.carousel.min.css" integrity="sha512-tS3S5qG0BlhnQROyJXvNjeEM4UpMXHrQfTGmbQ1gKmelCxlSEBUaxhRBj/EFTzpbP4RVSrpEikbmdJobCvhE3g==" crossorigin="anonymous" referrerpolicy="no-referrer" /> -->
    <!-- <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/OwlCarousel2/2.3.4/assets/owl.theme.default.css" integrity="sha512-OTcub78R3msOCtY3Tc6FzeDJ8N9qvQn1Ph49ou13xgA9VsH9+LRxoFU6EqLhW4+PKRfU+/HReXmSZXHEkpYoOA==" crossorigin="anonymous" referrerpolicy="no-referrer" /> -->
    <div class="dest_slider">
        <div class="owl-carousel">
            <img class="slider_item" src="../assets/images/dest_sky.svg" alt="">
            <img class="slider_item" src="../assets/images/dest_forest1.svg" alt="">
            <img class="slider_item" src="../assets/images/dest_way1.svg" alt="">
            <img class="slider_item" src="../assets/images/dest_mountain1.svg" alt="">
            <img class="slider_item" src="../assets/images/dest_seaPath.svg" alt="">
            <img class="slider_item" src="../assets/images/dest_manBridge.svg" alt="">
        </div>
        <img class="slider_prew" src="../assets/images/arrow_leftRound.svg" alt="arrow">
        <img class="slider_next" src="../assets/images/arrow_rightRound.svg" alt="arrow">
    </div>
</template>


<style scoped>
/* destinations images (slider) */
.dest_slider {
    display: flex;
    align-items: center;
    justify-content: none;
    max-width: 1173px;
    flex-shrink: 0;
    margin-top: 50px;
    margin-bottom: 50px;
    position: relative;
}

/* slider buttons (prew, next) */
.slider_prew {
    position: absolute;
    top: 50%;
    left: -0;
    transform: translateY(-50%);
    z-index: 2;
    justify-content: flex-start;
} 
.slider_next {
    position: absolute;
    top: 50%;
    right: -0;
    transform: translateY(-50%);
    z-index: 2;
    justify-content: flex-end;
} 

.dest_slider .owl-carousel .owl-stage-outer .owl-stage{
    display: flex;
    align-items: center;
}

.slider_item{
    transition: all 700ms ease;
    border-radius: 35px;
}

.dest_slider .active .slider_item:not(.center) {
    width: 335px;
    margin: 0 auto;
    /* margin-top: 27px; */ /* instead  align-items: center; */
}

/* onFocusImage  */
.destination .dest_slider .center  .slider_item {
    width: 380px;
    /* margin-top: 0; */ /* instead  align-items: center; */
}
.active::after {
    display: none;
}

</style>

