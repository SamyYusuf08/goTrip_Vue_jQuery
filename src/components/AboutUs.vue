<script>
    export default{
    name: "AboutUs",
};

</script>

<template>
    <section class="about_us">
        <img class="about_img"  src="../assets/images/girl_map.svg" alt="">
        <div class="about_info">
            <div class="about_feedback">
                <p class="about_text">What do customers say about us?</p>
                <div class="alp_block">
                    <img class="alp_img" src="../assets/images/alpanasap.svg" alt="">
                    <span class="alp_info">
                        <h4 class="alp_title">Alpanasap</h4>
                        <p class="alp_text">Japung, Indonesia</p>
                    </span>
                </div>
                <p class="feedback_text">Very satisfying service makes it comfortable, a beautiful place in the world. </p>
                <img class="feedback_img" src="../assets/images/stars-rating.svg" alt="">
            </div>
        </div>
    </section>
</template>

<style scoped>
.about_us {
    display: flex;
    align-items: center;
    gap: 70px;
    padding-top: 100px;
    padding-bottom: 100px;
}

.about_img {
    max-width: 478px;
    border-radius: 35px;
}

/* feedback--block */
.about_feedback {
    max-width: 565px;
    font-weight: 500;
}

.about_text {
    font-size: 45px;
}


/* alpanasap--block */
.alp_block {
    display: flex;
    align-items: center;
    margin-top: 40px;
    gap: 20px;
}

.alp_img {
    width: 134px;
    height: 134px;
    border-radius: 50%;
    background-color: #ff7b4e;
}
.alp_title {
    font-size: 33px;
    font-weight: 500;
}

.alp_text {
    margin-top: 15px;
    font-size: 25px;
    font-weight: 400;
    opacity: .5;
}

.feedback_text {
    margin-top: 40px;
    margin-bottom: 30px;
    font-size: 22px;
    font-weight: 400;
    opacity: .5;
}
</style>