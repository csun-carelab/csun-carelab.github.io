---
title: Team
nav:
  order: 2
  tooltip: The people who make it happen!
---

# {% include icon.html icon="fa-solid fa-users" %}Team

Our lab is currently located in [ATEC 226](https://www.csun.edu/engineering-computer-science/college/research-centers/autodesk-technology-engagement-center). We are actively looking for graduate and undergradute students to join our research group!
Please send an email with your resume and a short description of your interests to Prof. Nemlekar at <span style="color: tomato;">heramb.nemlekar@csun.edu</span>

{% include section.html %}

<div class="team-row">
{% include list.html data="members" component="portrait" filter="role == 'principal-investigator'" %}
</div>

<div class="team-row">
{% include list.html data="members" component="portrait" filter="role == 'grad' && group != 'alum'" %}
</div>

<div class="team-row">
{% include list.html data="members" component="portrait" filter="role == 'undergrad' && group != 'alum'" %}
</div>

{% include section.html %}

## Alumni

<table>
  <tr><th>Name</th><th>CSUN Role</th><th>Years</th><th>Next Role</th></tr>
  {% for member in site.members %}
    {% if member.group == 'alum' %}
    <tr>
      <td>{{ member.name }}</td>
      <td>{{ site.data.types[member.role].description }}</td>
      <td>{{ member.years }}</td>
      <td>{{ member.next-role }}</td>
    </tr>
    {% endif %}
  {% endfor %}
</table>

{% include section.html background="images/background.webp" dark=false %}

*"Scenius stands for the intelligence and the intuition of a whole cultural scene. It is the communal form of the concept of the genius." - Brian Eno*

{% include section.html %}

{% capture content %}

{% include figure.html image="images/robot1.jpg" %}
{% include figure.html image="images/compute1.jpg" %}
{% include figure.html image="images/robot2.jpeg" %}

{% endcapture %}

{% include grid.html content=content %}
