---
title: "PRISM Lab - Others"
layout: gridlay
excerpt: "PRISM Lab: Others"
sitemap: false
permalink: /others/
---

<!-- # Project, Awards, Seminars, and Professional Services -->

## <span class="i18n-en">Conference Deadlines</span><span class="i18n-ko">학회 논문 마감일</span>
{: #deadlines style="scroll-margin-top: 70px"}

{::nomarkdown}
{% include deadlines.html %}
{:/nomarkdown}

<hr class="others-rule">

## <span class="i18n-en">Project</span><span class="i18n-ko">프로젝트</span>

<div style="text-align: justify;">

- Development of a unified diagnostic framework for mental disorder/brain disease through user-independent and protocol-agnostic EEG representation based on interpretable topological deep learning techniques (approximately $400,000), National Research Foundation of Korea-Outstanding Young Scientist Grant
	- 해석 가능한 위상적 딥러닝 기술 기반 사용자-독립적, 프로토콜-무관한 뇌전도 표현을 통한 정신장애/뇌질환 통합 진단 프레임워크 개발 (약 5.6억원), 한국연구재단-우수신진연구 (2025-2028)

## <span class="i18n-en">Awards</span><span class="i18n-ko">수상</span>
- Sungshin Excellent Teaching Award, Sungshin Women's University (2024)
- Korea University Achievement Award, Korea University (2022)
- NAVER Ph.D. Fellowship (~$5,000), NAVER (2021)
- Fundamental Scientist Scholarship (~$20,000), JW Foundation (2021)
- Outstanding Trainee Award, Korean Society for Human Brain Mapping (2021)
- Graduate School Junior Research Fellow Grant, Korea University (2021)
- Best Paper Award, Korea University (2021)
- Student Award, International BCI Society (2021, 2018)
- Best Presentation Award, Korean Society for Human Brain Mapping (2019)
- Best Paper Award, Korea Computer Congress (2018)

## <span class="i18n-en">Seminars</span><span class="i18n-ko">세미나</span>
- 2025 명지병원 스포츠의학 최신지견 심포지엄-스포츠 의학 분야에서 꼭 알아두어야 할 인공지능의 현재와 미래, 명지병원 (2025)
- Deep Representation Learning in EEG Analysis, Korean Society for EEG and Neurophysiology (2024)
- Design and Implementation of Deep Learning Models using PyTorch, Sungshin Women's University (2024)
- Deep Representation Learning in Biomedicine, The Catholic University of Korea (2024)
- SK Winter Data Science Engineer School, SK Inc. (2023)
- Deep Reinforcement Learning and Applications, SK hynix Inc. (2022)

## <span class="i18n-en">Professional Services</span><span class="i18n-ko">학회 활동</span>
### <span class="i18n-en">Advisory</span><span class="i18n-ko">자문</span>
- 초거대 AI 확산 조성 사업(군 대상품 상태 검사 데이터), (주)에스지앤아이 (2024)

### <span class="i18n-en">Committee</span><span class="i18n-ko">위원회</span>
- 제4기 국가산학연협력위원회, 교육부 (2026~2028)

### <span class="i18n-en">Reviewers</span><span class="i18n-ko">논문 심사</span>
- IEEE Transactions on Medical Imaging, Cybernetics, Industrial Informatics, Neural Networks and Learning Systems, etc.
- Scientific Reports, Biomedical Signal Processing and Control, Artificial Intelligence in Medicine etc.
- MICCAI, ICASSP, ACPR, etc.
</div>

<hr class="others-rule">

## <span class="i18n-en">Playground</span><span class="i18n-ko">놀이터</span>
{: #playground style="scroll-margin-top: 70px"}

<iframe id="pgframe" src="{{ site.url }}{{ site.baseurl }}/pg/index.html" title="PRISM Playground"
        style="width:100%;border:0;display:block;height:900px"></iframe>

<script>
(function () {
  var f = document.getElementById('pgframe');
  if (!f) return;
  var ro = null;
  var firstLoad = true;

  function scrollToTop() {
    try {
      var y = f.getBoundingClientRect().top + window.pageYOffset - 64;
      window.scrollTo(0, y < 0 ? 0 : y);
    } catch (e) {}
  }

  function resize() {
    try {
      var d = f.contentWindow.document;
      // Measure the content itself: scrollHeight never drops below the current
      // iframe height, so it would leave a blank gap after "Show less".
      var r = d.createRange();
      r.selectNodeContents(d.body);
      var cs = f.contentWindow.getComputedStyle(d.body);
      var h = Math.ceil(r.getBoundingClientRect().bottom + f.contentWindow.pageYOffset +
        parseFloat(cs.paddingBottom) + parseFloat(cs.marginBottom)) + 4;
      if (h > 60) f.style.height = h + 'px';
    } catch (e) {}
  }

  function hook() {
    resize();
    [120, 350, 800, 1500].forEach(function (t) { setTimeout(resize, t); });
    if (!firstLoad) { scrollToTop(); setTimeout(scrollToTop, 120); }
    firstLoad = false;
    try {
      if (ro) ro.disconnect();
      ro = new ResizeObserver(resize);
      [].forEach.call(f.contentWindow.document.body.children, function (el) { ro.observe(el); });
    } catch (e) {}
  }

  f.addEventListener('load', hook);
  window.addEventListener('resize', resize);
  setInterval(resize, 1000);   // safety net (fonts, late layout, in-iframe navigation)
})();
</script>

<span class="i18n-en">You can now enjoy a wider variety of playgrounds in the <a href="https://apps.apple.com/us/app/prism-lab/id6796623651">PRISM Lab app</a>, now available on the App Store.</span><span class="i18n-ko">App Store에 출시된 <a href="https://apps.apple.com/us/app/prism-lab/id6796623651">PRISM Lab 애플리케이션</a>에서 보다 다양한 플레이그라운드를 즐길 수 있습니다.</span>

<span class="i18n-en">Find the <a href="https://drive.google.com/file/d/1KeFzJNvkTJ5GSU-mfwoRmNlDGc5R9VwZ/view?usp=drivesdk">Google Drive link</a> for Android devices.</span><span class="i18n-ko">Android 기기 사용자들은 구글 드라이브 링크에서 <a href="https://drive.google.com/file/d/1KeFzJNvkTJ5GSU-mfwoRmNlDGc5R9VwZ/view?usp=drivesdk">apk 파일</a>을 설치해주세요.</span>

<span class="i18n-en">Developer Contact: dwight1014@gmail.com</span><span class="i18n-ko">개발자 연락처: dwight1014@gmail.com</span>

<span class="i18n-en">Explore a wide range of ML/AI concepts — including machine learning and deep learning — hands-on through interactive playgrounds on your iPhone and iPad. The app also covers foundational concepts you'll need before diving into AI, such as basic mathematics and data structures. You can adjust settings yourself to see how the results change, and learn each concept through accompanying explanatory text.</span><span class="i18n-ko">iPhone 및 iPad에서 머신러닝, 딥러닝 등 다양한 ML/AI 개념들에 대해 직접 Playground를 통해 실험해보세요. 기초 수학이나 자료구조 등 AI를 탐구하기 전에 필요한 개념들을 포함하고 있습니다. 직접 설정값들을 조정해서 실험 결과를 바꿀 수 있고, 설명 텍스트를 통해 개념들에 대해 학습할 수 있습니다.</span>

<span class="i18n-en">Privacy Policy: We do not collect any personal data or information from our users.</span><span class="i18n-ko">개인정보 처리방침: 저희는 사용자로부터 어떠한 개인정보나 데이터도 수집하지 않습니다.</span>
