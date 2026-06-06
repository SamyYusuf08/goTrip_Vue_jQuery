<script>
export default {
  name: "Explores",
};
</script>

<template>
  <div class="explore">
    <img class="explore_img el_1" src="../assets/images/cta-el-01.svg" alt="" />
    <div class="explore_info">
      <h3 class="explore_title">
        Prepare Yourself And Start Exploring With Us.
      </h3>
      <p class="explore_text">There's the best discount for you today.</p>
      <button href="#!" class="btn explore_btn" type="button">
        Get Started
      </button>
    </div>
    <img class="explore_img el_2" src="../assets/images/cta-el-02.svg" alt="" />
  </div>
</template>

<style scoped>
.explore {
  background-color: #ffffff;
  border-radius: 60px;
  display: block;
  text-align: center;
  position: relative;
  margin-top: 100px;
  margin-bottom: 100px;
  box-shadow: 0px 10px 26px -8px rgba(57, 58, 58, 0.75);
  padding: 80px;
}

.explore_img {
  position: absolute;
  z-index: 0;
}

.explore .el_1 {
  right: 10vw;
  top: 2vw;
}
.explore .el_2 {
  left: 10vw;
  bottom: 1vw;
}

.explore_title {
  width: 519px;
  font-size: 35px;
  font-weight: 500;
  margin: 0 auto;
}

.explore_text {
  font-size: 25px;
  font-weight: 400;
  padding-top: 30px;
  padding-bottom: 70px;
  opacity: 0.5;
}

.explore_btn {
  font-size: 18px;
  border-radius: 20px;
  padding: 20px 35px;
}

@media (min-width: 1400px) {
  .explore {
    padding: 150px;
  }

  .explore .el_1,
  .explore .el_2 {
    width: 100px;
  }

  .explore_title {
    font-size: 45px;
    font-weight: 500;
  }

  .explore_text {
    font-size: 30px;
    opacity: 0.5;
  }

  .explore_btn {
    font-size: 18px;
    border-radius: 30px;
    padding: 30px 45px;
  }
}

@media (max-width: 1100px) {
  .explore {
    padding: 60px;
  }

  .explore .el_1 {
    right: 6vw;
    top: 2vw;
    width: 6vw;
  }
  .explore .el_2 {
    width: 6vw;
  }

  .explore_title {
    font-size: 28px;
  }

  .explore_text {
    font-size: 22px;
    padding-bottom: 50px;
  }

  .explore_btn {
    font-size: 16px;
    padding: 16px 4vw;
  }
}
</style>
