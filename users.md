---
layout: page
title: Użytkownicy
permalink: /users/
---

{% for user in site.data.users %}
<p>{{ user.name }} ({{ user.age }} lata)</p>
{% endfor %}