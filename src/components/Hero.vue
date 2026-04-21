<script>
export default{
    name: "Hero",
};
</script>

<template>
    <div class="hero">
        <div class="hero_content">
            <p class="hero_badge">exsplore the world</p>
            <h2 class="hero_title">Explore The Natural Beauty Of Halmahera With Us</h2>
            <p class="hero_text">explore the beauty of god's earth in a beautiful forest and have fun</p>
            <button class="btn hero_btn" type="button">Exsplore Now</button>
            <img class="el_1" src="../assets/images/el-1.svg" alt="">
            <img class="el_2" src="../assets/images/el-2.svg" alt="">
            <img class="el_3" src="../assets/images/el-3.svg" alt="">
            <img class="el_4" src="../assets/images/el-4.svg" alt="">
            <img class="hero_img" src="../assets/images/girl.svg" alt="">
        </div>
    </div>
</template>


<style scoped>

/* 2nd Hero--section */
.hero {
    position: relative;
}

.hero_content {
    margin-top: 100px;
    width: 600px;
    align-items: center;
    color: #fff;
}

.hero_img {
    position: absolute;
    top: -190px;
    right: -80px;
}
.hero_content .el_1 {
    position: absolute;
    top: -10px;
    right: 600px;
}
.hero_content .el_2 {
    position: absolute;
    top: 30px;
    right: 0px;
}
.hero_content .el_3 {
    position: absolute;
    top: 560px;
    right: 650px;
}
.hero_content .el_4 {
    position: absolute;
    top: 510px;
    right: -20px;
} 

.hero_badge {
    font-weight: 300;
    background-color: rgba(255, 255, 255, 0.3);
    width: 200px;
    padding: 10px 10px;
    text-align: center;
    border-radius: 15px;
}

.hero_title {
    font-size: 55px;
    font-weight: 300;
    margin-top: 15px;
}

.hero_text {
    margin-top: 40px;
    width: 500px;
    opacity: .5;
    font-weight: 600;
    font-size: 25px;
}

.hero_btn {
    font-weight: 500;
    font-size: 25px;
    padding: 25px 45px;
    margin-top: 50px;
}

</style>
