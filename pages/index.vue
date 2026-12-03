<template>
  <div class="container">
    <h1 style="display: none;">skådespelerska / sångerska / musikalartist</h1>
    <div class="big-image">
      <img
        alt=""
        style="display: block; width: 100%; height: 100%; object-position: 46.91% 0%; object-fit: cover;"
        src="/sexy_crop.jpg">
    </div>
    <div class="text-section">
      <h3>skådespelerska / sångerska / musikalartist</h3>
    </div>
    <div class="big-image info-section expand" style="position: relative;">
      <div class="info-box">
        <div class="box-welcome">
          Välkommen
        </div>
        <div class="box-text">
          Frida Linnell är utbildad vid Högskolan för Scen och Musik i Göteborg och arbetar
          som frilansande skådespelerska inom flera konstnärliga områden. Frida är hösten
           2026 aktuell i <a href="https://www.uppsalastadsteater.se/forestallningar/stadens-ljus/" target="_blank">Stadens ljus</a> på Uppsala Stadsteater.
        </div>
        <nuxt-link to="/om-mig" class="box-button">Om mig</nuxt-link>
      </div>
    </div>
    <div class="quote-section">
      <h2>“I Frida Linnell bor en framtida musikalstjärna helt klart”</h2>
      <p>— Kulturnytt</p>
    </div>
  </div>
</template>

<script>
export default {}
</script>

<style lang="scss" scoped>
.big-image {
  height: 100vh;

  &.expand {
    height: 200vh;

    @media screen and (min-width: 400px) {
      height: 150vh;
    }

    @media screen and (min-width: 800px) {
      height: 100vh;
    }
  }
}

.info-section {
  background-image: url('/gurlll_liggande.png');
  background-size: cover;
  background-position: 5% 0%;
  padding: 65vh 6vw 4vw 6vw;


  @media screen and (min-width: 800px) {
    display: block;            // desktop: as before
    padding: 5vw 10vw 4vw 10vw;
    background-position: 82.91% 0%;
  }

  @media screen and (min-width: 800px) {
    padding: 5vw 10vw 4vw 10vw;
    background-position: 82.91% 0%;   // desktop: as before
  }

  @media screen and (min-width: 1400px) {
    padding: 5vw 6vw 4vw 60%;
  }

  .info-box {
    padding: 40px 40px 55px 40px;
    background-color: #fff;
    
    .box-welcome {
      font-size: 40px;
      color: #000;
      margin-bottom: 30px;

      @media screen and (min-width: 350px) {
        font-size: 48px;
      }
    }
    .box-text {
      font-family: 'Source Sans Pro', sans-serif;
      font-weight: 300;
      margin-bottom: 50px;
      font-size: 18px;
      color: #000;

      @media screen and (min-width: 350px) {
        font-size: 20px;
      }
    }
    .box-button {
      font-family: 'Source Sans Pro', sans-serif;
      padding: 16px;
      width: 104px;
      border-radius: 4px;
      font-size: 20px;
      color: #fff;
      background-color: #be9e63;
      border-color: #be9e63;
      text-decoration: none;
    }
  }
}

.text-section {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 33vh;
  background-color: #fff;
  font-size: calc(1.44vw + 1rem);
  text-align: center;
}

.quote-section {
  background-color: #fff;
  display: flex;
  flex-direction: column;
  padding: 5vmax calc(20vw + 1rem);
  align-items: center;
  justify-content: center;
  min-height: 33vh;
  text-align: center;

  p {
    margin: 1rem 0;
  }
}
</style>
