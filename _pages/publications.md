---
title: "PRISM Lab - Publications"
layout: gridlay
excerpt: "PRISM Lab -- Publications."
sitemap: false
permalink: /publications/
---

# <span class="i18n-en">Publications</span><span class="i18n-ko">논문</span>

<a href="{{ site.url }}{{ site.baseurl }}/paper-status" style="display:inline-block;margin:4px 0 8px;padding:7px 18px;border-radius:999px;background:#5b21b6;color:#fff;font-size:14px;font-weight:600"><span class="i18n-en">Go to the paper status board →</span><span class="i18n-ko">논문 현황 보드 바로가기 →</span></a>

## <span class="i18n-en">Highlights</span><span class="i18n-ko">주요 논문</span>

**<span class="i18n-en">At the end of this page, you can find the [full list of publications, proceedings, domestic papers, and patents](#publications-and-proceedings).</span><span class="i18n-ko">이 페이지 하단에서 [국제 논문·국내 논문·특허 전체 목록](#publications-and-proceedings)을 확인할 수 있습니다.</span>**

{% assign number_printed = 0 %}
{% for publi in site.data.publist %}

{% assign even_odd = number_printed | modulo: 2 %}
{% if publi.highlight == 1 %}

{% if even_odd == 0 %}
<div class="row">
{% endif %}

<div class="col-sm-6 clearfix">
 <div class="well" style="text-align: justify;">
  <pubtit>{{ publi.title }}</pubtit>
  <img src="{{ site.url }}{{ site.baseurl }}/images/pubpic/{{ publi.image }}" class="img-responsive" width="33%" style="float: left; margin-right: 10px;" />
  <p><span class="i18n-en">{{ publi.description }}</span><span class="i18n-ko">{{ publi.description_ko }}</span></p>
  <p><em>{{ publi.authors | replace: "*", "&#42;" }}</em></p>
  <p><strong><a href="{{ publi.link.url }}">{{ publi.link.display }}</a></strong></p>
  <p class="text-danger"><strong> {{ publi.news1 }}</strong></p>
  <p> {{ publi.news2 }}</p>
 </div>
</div>

{% assign number_printed = number_printed | plus: 1 %}

{% if even_odd == 1 %}
</div>
{% endif %}

{% endif %}
{% endfor %}

{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 1 %}
</div>
{% endif %}

<p> &nbsp; </p>

## <span class="i18n-en">International Publications and Proceedings</span><span class="i18n-ko">국제 논문 및 학술대회 논문</span>
{: #publications-and-proceedings}

{% for publi in site.data.publist %}

<div style="text-align: justify; margin-bottom: 15px;">
  <strong>{{ publi.title }}</strong> <br />
  <em>{{ publi.authors | replace: "*", "&#42;" }} </em><br />
  <a href="{{ publi.link.url }}">{{ publi.link.display }}</a>
</div>

{% endfor %}

## <span class="i18n-en">Domestic Papers</span><span class="i18n-ko">국내 논문</span>
{: #domestic-papers}

{% for publi in site.data.domestic_publist %}

<div style="margin-bottom: 15px;">
  <strong>{{ publi.title }}</strong> <br />
  <em>{{ publi.authors | replace: "*", "&#42;" }} </em><br />
  {% if publi.link %}<a href="{{ publi.link }}">{{ publi.venue }}</a>{% else %}{{ publi.venue }}{% endif %}
</div>

{% endfor %}

## <span class="i18n-en">Patents</span><span class="i18n-ko">특허</span>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>강종구, 이채린, 황은서, 고원준</em><br />
  다중 교사 앙상블 지식 증류를 이용한 해석 가능한 표형 의료 데이터 분류 방법<br />
  출원번호: 10-2026-0123468, 출원일자: 2026.07.06
</div>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>고원준, 조민서, 김연지</em><br />
  교모세포종 병변 변화 예측 방법<br />
  출원번호: 10-2026-0095562, 출원일자: 2026.05.27
</div>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>고원준, 윤여빈, 강윤경</em><br />
  중환자실 재실 기간 예측 방법<br />
  출원번호: 10-2026-0087608, 출원일자: 2026.05.14
</div>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>고원준, 강윤경, 박찬미, 김연지</em><br />
  비지도 학습 기반 수면 무호흡 판별 방법<br />
  출원번호: 10-2026-0060026, 출원일자: 2026.04.02
</div>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>고원준, 김연지, 조민서, 강윤경</em><br />
  자가지도학습모델을 이용한 원발불명암 진단 방법<br />
  출원번호: 10-2026-0060016, 출원일자: 2026.04.02
</div>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>고원준, 박찬미, 조민서, 김연지</em><br />
  그래프 기반 표현형-유전형 관계 모델링을 이용한 자기지도 학습 기반 신경퇴행성 질환 패턴 인식 방법<br />
  출원번호: 10-2025-0201986, 출원일자: 2025.12.17
</div>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>고원준, 최정원, 윤여빈</em><br />
  다중채널 뇌전도 신호 기반 신경발달장애 진단 시스템<br />
  출원번호: 10-2025-0201060, 출원일자: 2025.12.16
</div>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>고원준, 강종구, 최정원</em><br />
  뇌전도 신호를 이용한 자기지도학습 기반 피로 상태 추정 학습 모델 구축 방법 및 이를 이용한 피로 상태 추정 장치<br />
  출원번호: 10-2025-0190652, 출원일자: 2025.12.04
</div>

<div style="text-align: justify; margin-bottom: 15px;">
  <em>석흥일, 고원준</em><br />
  딥러닝 기반 유전자형-표현형 데이터 분석 및 질병 진단 방법 및 장치<br />
  등록번호: 10-2747717, 등록일자: 2024.12.24
</div>
