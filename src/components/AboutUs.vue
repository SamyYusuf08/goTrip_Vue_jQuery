<script>
export default {
  name: "AboutUs",
};
</script>

<template>
  <section class="about_us">
    <img class="about_img" src="../assets/images/girl_map.svg" alt="" />
    <div class="about_info">
      <div class="about_feedback">
        <p class="about_text">What do customers say about us?</p>
        <div class="alp_block">
          <img class="alp_img" src="../assets/images/alpanasap.svg" alt="" />
          <span class="alp_info">
            <h4 class="alp_title">Alpanasap</h4>
            <p class="alp_text">Japung, Indonesia</p>
          </span>
        </div>
        <p class="feedback_text">
          Very satisfying service makes it comfortable, a beautiful place in the
          world.
        </p>
        <img
          class="feedback_img"
          src="../assets/images/stars-rating.svg"
          alt=""
        />
      </div>
    </div>
  </section>
</template>

<style scoped>
.about_us {
  display: flex;
  align-items: center;
  gap: 10vw;
  padding-top: 100px;
  padding-bottom: 100px;
}

.about_img {
  max-width: 400px;
  border-radius: 35px;
}

/* feedback--block */
.about_feedback {
  max-width: 565px;
  font-weight: 500;
}

.about_text {
  font-size: 40px;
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
  font-size: 28px;
  font-weight: 500;
}

.alp_text {
  margin-top: 15px;
  font-size: 22px;
  font-weight: 400;
  opacity: 0.5;
}

.feedback_text {
  margin-top: 40px;
  margin-bottom: 30px;
  font-size: 18px;
  font-weight: 400;
  opacity: 0.5;
}

@media (min-width: 1400px) {
  .about_us {
    display: flex;
    align-items: center;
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
    opacity: 0.5;
  }

  .feedback_text {
    margin-top: 40px;
    margin-bottom: 30px;
    font-size: 22px;
    font-weight: 400;
    opacity: 0.5;
  }
}

@media (max-width: 1100px) {
  .about_us {
    gap: 3vw;
    padding-top: 40px;
    padding-bottom: 40px;
  }

  .about_img {
    max-width: 350px;
    border-radius: 25px;
  }

  .about_text {
    font-size: 28px;
  }

  /* alpanasap--block */
  .alp_block {
    display: flex;
    align-items: center;
    margin-top: 40px;
    gap: 20px;
  }

  .alp_img {
    width: 110px;
    height: 110px;
  }
  .alp_title {
    font-size: 24px;
    font-weight: 500;
  }

  .alp_text {
    margin-top: 10px;
    font-size: 18px;
  }

  .feedback_text {
    margin-top: 20px;
    margin-bottom: 20px;
    font-size: 18px;
  }

  .feedback_img {
    width: 25vw;
  }
}
</style>
