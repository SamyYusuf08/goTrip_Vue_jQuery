<script>
    export default{
    name: "Subscribe",
};
    
</script>

<template>
    <div class="subscribe">
        <h3 class="subscribe_title">Subscribe To Our Newsletter</h3>
        <div class="email_block">
            <input class="subscribe_email"  type="email" placeholder="Yourmail@mail.com">
            <a href="#!" class="btn subscribe_btn " type="button">Subscribe</a>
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
    width: 494px;
    font-size: 55px;
    font-weight: 600;
    margin: 0 auto;
    margin-bottom: 30px;
}

.email_block {
    width: 800px;
    max-height: 129px;
    position: relative;
    margin: 0 auto;
}

.subscribe_email {
    width: 62%;
    padding: 0 32% 0 6%;
    height: 129px;
    border: 0;
    border-radius: 35px;
    font-size: 24px;
    /* outline: none; */
}

.subscribe_email::placeholder {
    font-family: "Poppins", sans-serif;
    font-size: 24px;
    opacity: .8;
}

.subscribe_btn {
    position: absolute;
    top: 20px;
    right: 3%;
    font-size: 25px;
    font-weight: 500;
    padding: 25px 50px;
}
</style>