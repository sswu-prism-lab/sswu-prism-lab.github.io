---
title: "PRISM Lab - Alumni"
layout: gridlay
excerpt: "PRISM Lab: Alumni"
sitemap: false
permalink: /alumni/
---

## <span class="i18n-en">Alumni</span><span class="i18n-ko">졸업생</span>

{% assign number_printed = 0 %}
{% for member in site.data.alumni_members %}

{% assign even_odd = number_printed | modulo: 2 %}

{% if even_odd == 0 %}
<div class="row" style="margin-top: 5px; margin-bottom: 5px;">
{% endif %}

<div class="col-sm-6 clearfix" style="margin-bottom: 5px;">
  <h4 style="margin-top: 5px; margin-bottom: 2px;">{{ member.name }}</h4>
  <i style="font-size: 0.95em; color: var(--muted, #555);"><span class="i18n-en">{{ member.duration }}</span><span class="i18n-ko">{{ member.duration_ko }}</span> <br> <span class="i18n-en">Role: {{ member.info }}</span><span class="i18n-ko">역할: {{ member.info_ko }}</span> <br> <span class="i18n-en">Achievements: {{ member.performance }}</span><span class="i18n-ko">성과: {{ member.performance_ko }}</span></i>
  <ul style="overflow: hidden; margin-bottom: 0;">

  </ul>
</div>

{% assign number_printed = number_printed | plus: 1 %}

{% if even_odd == 1 %}
</div>
{% endif %}

{% endfor %}

{% assign even_odd = number_printed | modulo: 2 %}
{% if even_odd == 1 %}
</div>
{% endif %}
