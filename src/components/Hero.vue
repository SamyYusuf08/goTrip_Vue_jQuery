<script>
export default {
  name: "Hero",
};
</script>

<template>
  <div class="hero">
    <div class="hero_content">
      <p class="hero_badge">exsplore the world</p>
      <h2 class="hero_title">
        Explore The Natural Beauty Of Halmahera With Us
      </h2>
      <p class="hero_text">
        explore the beauty of god's earth in a beautiful forest and have fun
      </p>
      <button class="btn hero_btn" type="button">Exsplore Now</button>
      <img class="el_1" src="../assets/images/el-1.svg" alt="" />
      <img class="el_2" src="../assets/images/el-2.svg" alt="" />
      <img class="el_3" src="../assets/images/el-3.svg" alt="" />
      <img class="el_4" src="../assets/images/el-4.svg" alt="" />
      <img class="hero_img" src="../assets/images/girl.svg" alt="" />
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
  right: -150px;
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
  right: 580px;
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
  font-size: 45px;
  font-weight: 300;
  margin-top: 15px;
}

.hero_text {
  margin-top: 32px;
  width: 500px;
  opacity: 0.5;
  font-weight: 600;
  font-size: 25px;
}

.hero_btn {
  font-weight: 500;
  font-size: 25px;
  padding: 25px 45px;
  margin-top: 50px;
}

/* adaptive */
@media (min-width: 1400px) {
  .hero_title {
    font-size: 55px;
  }

  .content {
    font-size: 52px;
  }
}

@media (max-width: 1100px) {
  .hero_content {
    width: 50%;
  }
  .hero_title {
    font-size: 28px;
  }
  .hero_text {
    font-size: 18px;
    width: 70%;
  }
  .hero_btn {
    font-weight: 400;
    font-size: 18px;
    padding: 2vw 4vw;
    margin-top: 6vw;
  }

  .hero_img {
    position: absolute;
    height: 90vh;
    right: -20%;
  }

  .hero_content .el_1 {
    height: 8vh;
    top: -1vw;
    right: 45vw;
  }
  .hero_content .el_2 {
    height: 5vh;
    top: 2vh;
    right: -5vw;
  }
  .hero_content .el_3 {
    height: 5vh;
    top: 45vh;
    right: 45vw;
  }
  .hero_content .el_4 {
    height: 8vh;
    top: 40vh;
    right: -5vw;
  }
}
</style>
