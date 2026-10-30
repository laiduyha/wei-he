---
title: Thời cuộc
permalink: /thoi-cuoc
classes: wide
---

![Chu Văn Củ, Trùng bình hội kỳ đồ (một đoạn), Cố cung Bắc Kinh]({{ 'assets/images/chu-van-cu-trong-binh-hoi-ky-do.jpg' | absolute_url }})
> <cite>
<a href="https://commons.wikimedia.org/wiki/File:Zhou_Wenju_%E9%87%8D%E5%B1%8F%E4%BC%9A%E6%A3%8B%E5%9B%BE_Palace_Museum,_Illustrated_Section.jpg" target="_blank">周文矩《重屏會棋圖》- Chu Văn Củ《Trùng bình hội kỳ đồ》, đời Nam Đường (Commons ghi niên đại 942 - 961, không ghi là bản chép; ảnh đã tăng tương phản) - Cố cung Bắc Kinh</a>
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
