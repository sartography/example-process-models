{% for message in messages %}
**{{ message.role | capitalize }}:** {{ message.content | truncate(200) }}

{% endfor %}
