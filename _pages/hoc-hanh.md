---
title: Học hành
permalink: /hoc-hanh
classes: wide
---

![Trịnh Ngọ Xương, Leo núi ngắm thác]({{ 'assets/images/zheng-wu-chang-deng-shan-guan-pu.jpg' | absolute_url }})
> <cite>
<a href="https://auction.artron.net/paimai-art37790702/" target="_blank">鄭午昌《登山觀瀑圖》- Trịnh Ngọ Xương《Leo núi ngắm thác》, năm 1947, màu trên giấy, trục đứng, 67 × 40 cm – qua đấu giá Thượng Hải Trường Thành, 2005</a>
</cite>

> Trịnh Ngọ Xương 鄭午昌 (1894 - 1952) là một trong những người dẫn đầu Hải phái, phái tranh Thượng Hải. Theo Shanghai Daily, ông vẽ cả sơn thủy, hoa và người, và gộp thơ, chữ, họa làm một trên mặt tranh. Trong tranh sơn thủy ông hay vẽ thật nhiều liễu, đến mức liễu thành dấu riêng của ông. Năm 1929 ông in bộ *Trung Quốc họa học toàn sử* 中國畫學全史. Đó là lối chung của ông; nguồn không bàn riêng bức này.\
>  \
> Bức tranh vẽ năm 1947, bài thơ đề và ba ấn nằm ở góc trên phải. Thác nước ở trên bên trái là một dải giấy để trắng chảy dài giữa hai vách xám; trên lối đá cạnh thác có hai người áo trắng, một người chống gậy. Bên phải là một cây tùng lớn, thân màu chàm đỏ, lá kim mực đậm pha xanh lục, cành vươn ngang sang trái; dưới gốc tùng, một người áo trắng đứng sát chân vách. Vách đá dựng bằng những nét quét dọc và mực loang xám, phía phải có một đỉnh núi nhọn tô đen. Một mảng mây lớn bên trái cũng để trống, lẫn vài cây trụi lá nét mảnh và một rặng thông nhỏ. Thác và mây đều là giấy trắng, nên khoảng trắng ấy chia vách thành từng khối và nối người dưới gốc tùng với hai người trên lối đá.
{: .notice--info .text-justify}

## Danh sách
{% assign posts = site.posts | where_exp: "item", "item.categories contains 'hoc-hanh'" %}
{% for post in posts %}
  {% include archive-single.html %}
{% endfor %}