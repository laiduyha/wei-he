---
title: Thời cuộc
permalink: /thoi-cuoc
classes: wide
---

![Trùng bình hội kỳ đồ, bản chép đời Bắc Tống của tranh Chu Văn Củ (một đoạn), Cố cung Bắc Kinh]({{ 'assets/images/chu-van-cu-trong-binh-hoi-ky-do.jpg' | absolute_url }})
> <cite>
<a href="https://commons.wikimedia.org/wiki/File:Zhou_Wenju_%E9%87%8D%E5%B1%8F%E4%BC%9A%E6%A3%8B%E5%9B%BE_Palace_Museum,_Illustrated_Section.jpg" target="_blank">周文矩《重屏會棋圖》- Chu Văn Củ《Trùng bình hội kỳ đồ》, bản chép đời Bắc Tống của tranh đời Nam Đường (theo Dư Huy 余辉, nghiên cứu viên Cố cung; ảnh đã tăng tương phản) - Cố cung Bắc Kinh</a><br>
<a href="https://www.thepaper.cn/newsDetail_forward_1597650" target="_blank">余辉《〈重屏会棋图〉与隐藏的残酷宫斗》- Dư Huy《Trùng bình hội kỳ đồ và cuộc đấu đá cung đình bị giấu kín》 - Bành Phái tân văn</a>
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
