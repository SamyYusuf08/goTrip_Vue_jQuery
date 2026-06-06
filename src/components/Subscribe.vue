<script>
export default {
  name: "Subscribe",
};
</script>

<template>
  <div class="subscribe">
    <h3 class="subscribe_title">Subscribe To Our Newsletter</h3>
    <div class="email_block">
      <input
        class="subscribe_email"
        type="email"
        placeholder="Yourmail@mail.com"
      />
      <a href="#!" class="btn subscribe_btn" type="button">Subscribe</a>
    </div>
  </div>
</template>

<style>
.subscribe {
  margin-top: 150px;
  margin-bottom: 100px;
  text-align: center;
}

.subscribe_title {
  width: 40vw;
  font-size: 42px;
  font-weight: 600;
  margin: 0 auto;
  margin-bottom: 30px;
}

.email_block {
  width: 60vw;
  max-height: 120px;
  position: relative;
  margin: 0 auto;
}

.subscribe_email {
  font-family: "Poppins", sans-serif;
  width: 62%;
  padding: 0 32% 0 6%;
  height: 129px;
  border: 0;
  border-radius: 35px;
  font-size: 24px;
}

.subscribe_email::placeholder {
  font-family: "Poppins", sans-serif;
  font-size: 20px;
  opacity: 0.8;
}

.subscribe_btn {
  position: absolute;
  top: 2vw;
  right: 3%;
  font-size: 20px;
  font-weight: 500;
  padding: 25px 50px;
}

@media (min-width: 1400px) {
  .subscribe_title {
    font-size: 55px;
  }

  .subscribe_email::placeholder {
    font-size: 24px;
    opacity: 0.8;
  }

  .subscribe_btn {
    top: 20px;
    right: 3%;
    font-size: 25px;
  }
}

@media (max-width: 1100px) {
  .subscribe {
    margin-top: 80px;
    margin-bottom: 80px;
  }

  .subscribe_title {
    width: 40vw;
    font-size: 32px;
    font-weight: 500;
  }

  .email_block {
    /* width: 60vw; */
    max-height: 100px;
  }

  .subscribe_email {
    height: 100px;
    border: 0;
    border-radius: 35px;
    font-size: 24px;
    /* outline: none; */
  }

  .subscribe_email::placeholder {
    font-size: 18px;
  }

  .subscribe_btn {
    position: absolute;
    top: 23px;
    font-size: 16px;
    padding: 15px 30px;
  }
}
</style>
