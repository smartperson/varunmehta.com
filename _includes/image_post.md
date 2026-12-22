{% capture year %}{{ page.date | date: "%Y" }}{% endcapture %}
{% capture month %}{{ page.date | date: "%m" }}{% endcapture %}
{% capture picture_url %}/img/{{year}}/{{month}}/{{include.img}}{% endcapture %}
{% include image.md image_url=picture_url %}
{% if include.caption %}<div align=center><em>{{include.caption}}</em></div>{% endif %}