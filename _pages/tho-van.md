---
title: Thơ văn
permalink: /tho-van
classes: wide
---

![Tương truyền Thẩm Chu, Phong cảnh người qua cầu]({{ 'assets/images/shen-zhou-landscape-man-crossing-bridge.jpg' | absolute_url }})
> <cite>
<a href="https://commons.wikimedia.org/wiki/File:Shen_Zhou_-_Landscape_with_Man_Crossing_Bridge_-_69.131.11_-_Metropolitan_Museum_of_Art.jpg" target="_blank">沈周《Landscape with Man Crossing Bridge》- Thẩm Chu《Phong cảnh người qua cầu》, tương truyền Thẩm Chu, tờ album, mực và màu trên giấy, 24,4 × 37,6 cm, Minh hoặc Thanh – Bảo tàng Metropolitan, New York (69.131.11)</a><br>
<a href="https://www.metmuseum.org/art/collection/search/53602" target="_blank">Trang tranh trên Bảo tàng Metropolitan</a>
</cite>

> Tờ tranh này ở Bảo tàng Metropolitan được ghi là tương truyền của Thẩm Chu 沈周, người lập ra phái Ngô ở Tô Châu. Wikipedia tiếng Anh viết rằng tranh ông tuân thủ nghiêm khuôn của các thầy đời Nguyên; ông nổi tiếng nhất với sơn thủy và hoa vẽ theo lối "không xương" (boneless), nhưng không phải lúc nào cũng vẽ trong khuôn chặt, mà hay pha những yếu tố thử nghiệm vào. Đó là lối chung của Thẩm Chu, không nói riêng tờ này.\
>  \
> Tranh khổ ngang. Một cây cầu đá thấp một nhịp bắc qua suối; người áo trắng đang qua cầu, tiểu đồng gánh đồ theo sau. Mái ngói lẫn trong khóm trúc, một cây tùng nghiêng trên vách, núi xa chỉ là vệt nhạt. Màu nhạt và nét mảnh khắp tờ, nên cảnh lặng, chỉ có người qua cầu là đang đi.
{: .notice--info .text-justify}

## Danh sách
{% assign posts = site.posts | where_exp: "item", "item.tags contains 'tho-van'" %}
{% for post in posts %}
  {% include archive-single.html %}
{% endfor %}
