<script>
    export default{
    name: "Explores",
};
</script>

<template>
<div class="explore">
    <img class="explore_img el_1" src="../assets/images/cta-el-01.svg" alt="">
        <div class="explore_info">
            <h3 class="explore_title">Prepare Yourself And Start Exploring With Us.</h3>
            <p class="explore_text">There's the best discount for you today.</p>
            <button href="#!" class="btn explore_btn " type="button">Get Started</button>
        </div>
    <img class="explore_img el_2" src="../assets/images/cta-el-02.svg" alt="" >
</div>
</template>

<style scoped>

.explore {
    height: 581px;;
    background-color: #ffffff;
    border-radius: 60px;
    display: block;
    text-align: center;
    position: relative;
    margin-top: 100px;
    margin-bottom: 100px;
    box-shadow: 0px 10px 26px -8px rgba(57, 58, 58, 0.75);
}

.explore_img {
    position: absolute;
    z-index: 0;
}

.explore .el_1 {
    right: 100px;
    top: 20px
}
.explore .el_2 {
    left: 100px;

}

.explore_title {
    width: 519px;
    font-size: 45px;
    font-weight: 500;
    margin: 0 auto;
    padding-top: 100px;
}

.explore_text {
    font-size: 30px;
    font-weight: 400;
    padding-top: 40px;
    padding-bottom: 80px;
    opacity: .5;
}

.explore_btn {
    font-size: 20px;
    border-radius: 20px;
    padding: 20px 35px;
}

</style>