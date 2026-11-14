<!-- @format -->

<template>
  <div>
    <HeaderCont />
    <TitleCont name1="about" name2="reference api" />
    <section class="cont__about">
      <div class="container">
        <div class="top__about">
          <img
            src="https://kimyihyung.github.io/reactapi/src/utils/img/aboutImg03.png"
            alt="이미지"
          />
          <h2>API로 만든 콘텐츠 사이트</h2>
          <p>
            Vue 3로 만든 API 연동 사이트입니다. YouTube, TMDB, Unsplash의 공개
            API를 연결해 영상과 영화, 사진 목록을 불러옵니다. 페이지마다 공통
            헤더와 푸터, 타이틀 컴포넌트를 재사용합니다.
          </p>
        </div>

        <div class="middle__about">
          <img
            src="https://kimyihyung.github.io/reactapi/src/utils/img/aboutImg01.jpg"
            alt="이미지"
          />
          <div class="desc">
            <h2>사용한 것</h2>
            <p>
              Vue 3와 Vue Router, Vuex로 화면을 나눴고 슬라이더는 Swiper를
              사용했습니다. 스타일은 SCSS로 작성했습니다. API 키는 소스에 넣지
              않고 환경 변수(VUE_APP_*)로 넣습니다.
            </p>
          </div>
        </div>

        <div class="bottom__about">
          <div class="desc">
            <h2>이 사이트에 대하여</h2>
            <p>
              외부 API를 어떻게 다루는지 확인하기 위한 연습용 사이트입니다. 실제
              서비스가 아니며, API 키가 없으면 목록이 비어 있을 수 있습니다.
            </p>
          </div>
          <img
            src="https://kimyihyung.github.io/reactapi/src/utils/img/aboutImg02.png"
            alt="이미지"
          />
        </div>
      </div>
    </section>
    <ContactCont />
    <FooterCont />
  </div>
</template>

<script>
import HeaderCont from "@/components/HeaderCont.vue";
import FooterCont from "@/components/FooterCont.vue";
import TitleCont from "@/components/TitleCont.vue";
import ContactCont from "@/components/ContactCont.vue";
export default {
  components: {
    HeaderCont,
    FooterCont,
    TitleCont,
    ContactCont,
  },
};
</script>

<style lang="scss">
.top__about {
  margin-bottom: 250px;
  h2 {
    font-family: var(--font-kor2);
    color: var(--black);
    width: 60%;
    font-size: 20px;
    font-weight: 400;
    margin-bottom: 30px;
  }
  p {
    font-family: var(--font-kor2);
    color: var(--black);
    width: 60%;
    font-size: 20px;
    font-weight: 400;
    margin-bottom: 20px;
  }
  img {
    width: 100%;
    vertical-align: top;
    margin-bottom: 50px;
  }
}
.middle__about {
  display: flex;
  margin-bottom: 250px;
  .desc {
    padding-left: 40px;
    width: 40%;
    h2 {
      font-family: var(--font-kor2);
      color: var(--black);
      font-size: 20px;
      font-weight: 400;
      margin-bottom: 30px;
    }
    p {
      font-family: var(--font-kor2);
      color: var(--black);
      font-size: 20px;
      font-weight: 400;
      margin-bottom: 20px;
    }
  }

  img {
    width: 60%;
    vertical-align: top;
    margin-bottom: 50px;
  }
}

.bottom__about {
  display: flex;
  .desc {
    padding-right: 40px;
    width: 40%;
    h2 {
      font-family: var(--font-kor2);
      color: var(--black);
      font-size: 20px;
      font-weight: 400;
      margin-bottom: 30px;
    }
    p {
      font-family: var(--font-kor2);
      color: var(--black);
      font-size: 20px;
      font-weight: 400;
      margin-bottom: 20px;
    }
  }

  img {
    width: 60%;
    vertical-align: top;
    margin-bottom: 50px;
  }
}
</style>
