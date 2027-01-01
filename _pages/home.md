---
title: "PRISM Lab - Home"
layout: homelay
excerpt: "PRISM Lab at Sungshin Women's University &rarr; SSWU"
sitemap: false
permalink: /
---

<style>
.rainbow-link {
  background: linear-gradient(90deg,
    rgb(188,90,93), rgb(242,221,134), rgb(111,142,114),
    rgb(75,85,210), rgb(119,94,145), rgb(188,90,93));
  background-size: 200% auto;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  -webkit-text-fill-color: transparent;
  font-weight: bold;
  text-decoration: underline;
  animation: rainbow-shift 4s linear infinite;
}
.rainbow-link:hover {
  animation-duration: 1.5s;
}
@keyframes rainbow-shift {
  0%   { background-position: 0% center; }
  100% { background-position: 200% center; }
}

/* ---- Dark mode: "Current Open Positions" box ---- */
html[data-theme="dark"] #open-positions {
  background-color: #201a2e !important;
  border-color: #4a3d6b !important;
  color: #d8c9f5 !important;
}
html[data-theme="dark"] #open-positions h4,
html[data-theme="dark"] #open-positions h4 strong {
  color: #ecdfff !important;
}
html[data-theme="dark"] #open-positions a:not(.rainbow-link) {
  color: #b79cf0;
}

/* ---- Light / dark logo swap (bottom of the page) ---- */
.logo-dark { display: none; }
html[data-theme="dark"] .logo-light { display: none; }
html[data-theme="dark"] .logo-dark { display: inline; }
</style>

<div id="open-positions" class="alert" role="alert" style="margin: 20px 0; line-height: 1.6; background-color: #fafdff; border: 1px solid #e9d5ff; color: #5b21b6; border-radius: 6px;">
  <h4 style="margin-top: 0; margin-bottom: 10px; color: #5b21b6;"><strong>📢 <span class="i18n-en">Current Open Positions</span><span class="i18n-ko">현재 모집 중인 자리</span></strong></h4>
  <p style="margin-bottom: 8px;"><span class="i18n-en">All positions are currently filled. New openings will be announced here:</span><span class="i18n-ko">현재 모든 자리가 충원되었습니다. 새로운 모집이 있으면 이곳에 공지하겠습니다:</span></p>
  <ul style="margin-bottom: 0; padding-left: 20px;">
    <!-- 박사/석사 과정 파트 취소선 적용 -->
    <li><del><strong><span class="i18n-en">Prospective Ph.D./Master Student: 3 (All openings have been filled.)</span><span class="i18n-ko">박사/석사 과정 지원자: 3 (모든 인원이 충원되었습니다.)</span></strong>
      <ul style="margin-top: 5px; margin-bottom: 0; padding-left: 20px; list-style-type: circle;">
        <li><span class="i18n-en">Topic: Biomedical data representation and/or statistical deep learning</span><span class="i18n-ko">주제: 생체의학 데이터 표현 및/또는 통계적 딥러닝</span></li>
        <li><span class="i18n-en">Required: Experience with PyTorch</span><span class="i18n-ko">필수: PyTorch 사용 경험</span></li>
      </ul>
    </del></li>
    <!-- 학부 인턴 파트 취소선 적용 -->
    <li><del><strong><span class="i18n-en">Undergraduate Intern: 2 (All openings have been filled.)</span><span class="i18n-ko">학부 인턴: 2 (모든 인원이 충원되었습니다.)</span></strong>
      <ul style="margin-top: 5px; margin-bottom: 0; padding-left: 20px; list-style-type: circle;">
        <li><span class="i18n-en">Topic: Biosignal representation or EHR analysis</span><span class="i18n-ko">주제: 생체신호 표현 또는 EHR 분석</span></li>
        <li><span class="i18n-en">Preferred: Experience with PyTorch, Sophomore or Junior student</span><span class="i18n-ko">우대: PyTorch 사용 경험, 2학년 또는 3학년 학생</span></li>
      </ul>
    </del></li>
  </ul>
  <p style="margin-bottom: 0;"><span class="i18n-en">If you are interested, please contact </span><span class="i18n-ko">관심이 있으시면 </span><a href="mailto:wjko@sungshin.ac.kr" class="rainbow-link">Prof. Wonjun Ko</a><span class="i18n-ko">에게 연락해 주세요</span>😄</p>
</div>

#### <span class="i18n-en">We are the Pattern Recognition and Intelligent System Modeling Lab!</span><span class="i18n-ko">우리는 패턴 인식 및 지능형 시스템 모델링 연구실입니다!</span>

<div style="text-align: justify;">

<div class="i18n-en" markdown="1">

Machine learning and deep learning have become the standard in many fields, including computer vision and natural language processing. Biomedical data, however, are noisy and scarce, and expert labels are slow and costly to obtain, so existing methods cannot simply be applied as they are.

From a data-oriented viewpoint, we develop theoretically sound representation learning algorithms and frameworks that reflect the distribution and structure of biomedical images, signals, graphs, tables, and text. We further aim to understand the brain and its diseases as a system of many interacting parts. Our current research interests are as follows.

- **Machine and Deep Learning:** We develop label-efficient algorithms and deep neural network structures grounded in the principles of Bayesian statistics, geometry, topology, and physics.

- **Biosignals and Brain–Computer Interface:** We read intention, sleep, fatigue, and signs of brain disease from electroencephalography (EEG), with models that carry over to new users.

- **Neuroimaging and Genomics:** We integrate brain images and genomic data to learn patterns of disease and support the diagnosis of neurodegenerative disease and cancer.

- **Trustworthy Healthcare AI:** We aim for models that present the reasons for each prediction along with its uncertainty, so that clinicians can rely on them.

- **Digital Brain Twins and Disease Ontology:** Grounded in systems science, we aim to build personalized virtual brains that simulate disease progression and treatment response, and an ontology that links genes, brain regions, symptoms, and diseases.

</div>

<div class="i18n-ko" markdown="1">

머신러닝과 딥러닝은 컴퓨터 비전과 자연어 처리를 비롯한 여러 분야에서 표준으로 자리 잡았습니다. 그러나 생체의학 데이터는 잡음이 많고 양이 적으며, 전문가의 레이블을 얻는 데에도 많은 시간과 비용이 들어 기존 방법을 그대로 적용하기 어렵습니다.

우리는 데이터 중심의 관점에서 이미지, 신호, 그래프, 테이블, 텍스트 등 다양한 양식의 생체의학 데이터를 다루며, 그 분포와 구조를 반영하여 이론적으로 견고한 표현 학습 알고리즘과 프레임워크를 개발합니다. 나아가 뇌와 질환을 수많은 요소가 상호작용하는 하나의 시스템으로 이해하고자 합니다. 현재 연구 관심 분야는 다음과 같습니다.

- **머신러닝·딥러닝:** 베이지안 통계, 기하학, 위상수학, 물리학의 원리에 기반하여, 적은 레이블로도 학습할 수 있는 알고리즘과 심층 신경망 구조를 개발합니다.

- **생체신호·뇌–컴퓨터 인터페이스:** 뇌전도(EEG)에서 의도, 수면 상태, 피로도, 뇌 질환의 징후를 읽어 내고, 새로운 사용자에게도 잘 작동하는 모델을 연구합니다.

- **신경영상·유전체:** 뇌 영상과 유전체 데이터를 통합하여 질환의 패턴을 학습하고, 신경퇴행성 질환과 암의 진단을 돕고자 합니다.

- **신뢰할 수 있는 헬스케어 인공지능:** 예측의 근거와 불확실성을 함께 제시하여, 의료진이 믿고 활용할 수 있는 모델을 지향합니다.

- **디지털 브레인 트윈·질병 온톨로지:** 시스템 과학에 기반하여, 질환의 경과와 치료 반응을 시뮬레이션하는 개인별 가상 뇌를 만들고, 유전자, 뇌 영역, 증상, 질환의 관계를 체계화한 온톨로지를 구축하고자 합니다.

</div>

<div markdown="0" id="carousel" class="carousel slide" data-ride="carousel" data-interval="4000" data-pause="hover" >
    <!-- Menu -->
    <ol class="carousel-indicators">
        <li data-target="#carousel" data-slide-to="0" class="active"></li>
        <li data-target="#carousel" data-slide-to="1"></li>
        <li data-target="#carousel" data-slide-to="2"></li>
        <li data-target="#carousel" data-slide-to="3"></li>
        <li data-target="#carousel" data-slide-to="4"></li>
        <li data-target="#carousel" data-slide-to="5"></li>
    </ol>

    <!-- Items -->
    <div class="carousel-inner" markdown="0">
        <div class="item active">
            <img src="{{ site.url }}{{ site.baseurl }}/images/slider/slide10.png" alt="Slide 10" />
        </div>
        <div class="item">
            <img src="{{ site.url }}{{ site.baseurl }}/images/slider/slide11.png" alt="Slide 11" />
        </div>
        <div class="item">
            <img src="{{ site.url }}{{ site.baseurl }}/images/slider/slide6.png" alt="Slide 6" />
        </div>
        <div class="item">
            <img src="{{ site.url }}{{ site.baseurl }}/images/slider/slide9.png" alt="Slide 9" />
        </div>
        <div class="item">
            <img src="{{ site.url }}{{ site.baseurl }}/images/slider/slide8.png" alt="Slide 8" />
        </div>
        <div class="item">
            <img src="{{ site.url }}{{ site.baseurl }}/images/slider/slide7.png" alt="Slide 7" />
        </div>
    </div>
  <a class="left carousel-control" href="#carousel" role="button" data-slide="prev">
    <span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
    <span class="sr-only">Previous</span>
  </a>
  <a class="right carousel-control" href="#carousel" role="button" data-slide="next">
    <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
    <span class="sr-only">Next</span>
  </a>
</div>

</div>

<!-- **We are looking for passionate new PhD/Master students to join the team!** -->

<figure class="fifth">
  <img class="logo-light" src="{{ site.url }}{{ site.baseurl }}/images/logopic/sswu_logo.png" style="width: 120px">
  <img class="logo-dark" src="{{ site.url }}{{ site.baseurl }}/images/logopic/sswu_logo_dark.png" style="width: 120px">
  <img class="logo-light" src="{{ site.url }}{{ site.baseurl }}/images/logopic/prism_lockup_h_light.svg" style="width: 200px">
  <img class="logo-dark" src="{{ site.url }}{{ site.baseurl }}/images/logopic/prism_lockup_h_dark.svg" style="width: 200px">
</figure>
