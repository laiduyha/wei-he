---
title: Chuyện người xưa
permalink: /chuyen-nguoi-xua
classes: wide
---

![Trương Đại Thiên, lão nhân ngồi dưới cành tùng]({{ 'assets/images/zhang-da-qian-kan-song-tu.jpg' | absolute_url }})
> <cite>
<a target="_blank" href="https://en.wikipedia.org/wiki/Chang_Dai-chien">
張大千（張爰）- Trương Đại Thiên (tên thật Trương Viên), tranh ký "爰翁", tên đặt theo hình, chưa rõ tên gốc
</a>
</cite>

> Trương Đại Thiên 張大千 tên thật là Trương Chính Quyền, sau đổi tên là Trương Viên 張爰, pháp hiệu Đại Thiên. Chữ ký trên tranh đọc như hai chữ "Viên ông", kèm hai ấn đỏ. Tên gốc của bức này chưa tìm được nguồn nào ghi.\
>  \
> Wikipedia tiếng Trung chia lối vẽ của ông thành ba chặng. Thời trẻ ông chép tranh cổ giống đến mức khó phân thật giả; tranh ông nhái Thạch Đào, Bát Đại Sơn Nhân lừa được cả họa sĩ và nhà sưu tập có tiếng, nên có biệt danh "Thạch Đào tái thế". Trung niên ông sang Đôn Hoàng chép bích họa, nét vẽ chuyển sang hùng hồn. Về già, ông lập ra lối bát mặc bát thái 潑墨潑彩. Đó là đường đi của cả đời họa sĩ; chưa nguồn nào nói bức này thuộc chặng nào.\
>  \
> Bức tranh chia ba tầng theo trục dọc. Trên cùng là một cành tùng vươn ngang từ phải sang, thân cong mực đậm, vảy vỏ chấm đen, lá kim xòe thành chùm như nan quạt, quanh lá loang một quầng lam nhạt. Ở giữa, một ông già đầu hói, râu dài ngồi xếp bằng trên đá, mặt quay sang phải, hai tay buông trên gối. Áo ông để trắng, chỉ có viền đen kéo nhanh và ngắt quãng; da mặt tô thật nhạt. Dưới cùng là tảng đá lớn bằng mực loang đậm nhạt, viền không rõ, điểm chút chàm và hồng, bên cạnh một khóm cỏ lá dài. Giữa người và đá để một khoảng giấy trống lớn. Kẹp giữa hai khối mực đậm của tùng và đá, chiếc áo trắng nhẹ hẳn đi, nên mắt người xem dừng lại ở người ngồi. Chữ đề đứng thành cột dọc bên trái.
{: .notice--info .text-justify}

Người xưa chí lớn can trường,\
Người xưa số kiếp trăm đường trầm luân.\
Người xưa trác tuyệt phong vân,\
Người xưa với cõi hồng trần trách than.\
 \
Ta nay một kiếp mê man,\
Ta nay theo vết kiến quang trần đời.\
Ta nay tìm khắp đất trời,\
Ta nay chép lại chuyện đời tích xưa.

> <cite>
<a target="_blank" href="https://wei-he.xyz">Wéi Hé</a>
</cite>

## Danh sách
{% assign pages = site.pages | where_exp: "item", "item.categories contains 'chuyen-nguoi-xua'" %}
{% for post in pages %}
  {% include archive-single.html %}
{% endfor %}