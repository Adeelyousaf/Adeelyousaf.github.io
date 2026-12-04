## Blog Posts

<ol class="pub-list">
{% for post in site.data.blog_posts %}
{% include pub-entry.html item=post %}
{% endfor %}
</ol>
