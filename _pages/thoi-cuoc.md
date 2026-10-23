---
title: Thời cuộc
permalink: /thoi-cuoc
classes: wide
---

![Minh Hoàng và Dương Quý phi chơi cờ vây, tranh cuộn, thế kỷ 17]({{ 'assets/images/minh-hoang-duong-quy-phi-choi-co.jpg' | absolute_url }})
> <cite>
<a target="_blank" href="https://commons.wikimedia.org/wiki/File:Emperor_Minghuang_and_Consort_Yang_Playing_Weiqi_1.png">
《明皇貴妃弈棋圖》- 《Minh Hoàng, Quý phi chơi cờ》, tranh cuộn đời Minh hoặc Thanh, trước đây gán cho Tiền Tuyển - Freer Gallery of Art
</a>
</cite>

## Danh sách
{% assign pages = site.pages | where_exp: "item", "item.categories contains 'thoi-cuoc'" %}
{% for post in pages %}
  {% include archive-single.html %}
{% endfor %}
{% assign posts = site.posts | where_exp: "item", "item.categories contains 'thoi-cuoc'" %}
{% for post in posts %}
  {% unless post.categories contains 'ly-quang-dieu' %}
    {% include archive-single.html %}
  {% endunless %}
{% endfor %}
