<script>
export default {
  name: "Navigation",
};
</script>

<template>
  <nav class="navigation">
    <ul class="nav_list">
      <li><a href="#!" class="home active">Home</a></li>
      <li><a href="#!" class="services">Services</a></li>
      <li><a href="#!" class="pricing">Pricing</a></li>
      <li><a href="#!" class="contact">Contact</a></li>
    </ul>
    <ul class="login_block">
      <li><a href="#!" class="signup">Sign up</a></li>
      <li><a class="btn login_btn" type="button">Login</a></li>
    </ul>
  </nav>
</template>

<style scoped>
.navigation {
  width: 75%;
  display: flex;
  justify-content: space-between;
}

.nav_list {
  width: 50%;
  max-width: 500px;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
}

/* .active::after {
    content: ' ';
    display: block;
    width: 40px;
    height: 4px;
    background: #c4c4c4;
    border-radius: 10px;
    position: relative;
    top: 4px;
} */

/* a:not(.active):not(.btn):hover::after {
    content: ' ';
    display: block;
    width: inherit;
    height: 4px;
    background: #c4c4c4;
    border-radius: 10px;
    position: relative;
    top: 4px;
} */

.login_block {
  width: 200px;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
}

.login_block .btn {
  border-radius: 50px;
}

.login_btn:hover {
  background: #ad2e04;
}

@media (min-width: 1400px) {
  .destination {
    min-height: 400px;
  }

  .dest_badge {
    font-size: 30px;
  }

  .dest_title {
    font-size: 55px;
  }

  .dest_text {
    font-size: 25px;
  }
}

@media (max-width: 1100px) {
  .destination {
    padding-top: 60px;
    padding-bottom: 40px;
  }

  .dest_info {
    margin-top: 0;
  }

  .dest_badge {
    font-size: 22px;
  }

  .dest_title {
    font-size: 35px;
  }

  .dest_text {
    font-size: 17px;
    width: 25vw;
  }

  .dest_btn {
    font-weight: 400;
    font-size: 16px;
    padding: 2vh 3vw;
    margin-top: 4vh;
  }
}
</style>
