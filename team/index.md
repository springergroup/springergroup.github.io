---
title: Team
nav:
  order: 3
  tooltip: About our team
---

# {% include icon.html icon="fa-solid fa-users" %}Team

We are biochemists, cell biologists and biophysicists from many countries, working together
in the Research II building on the Constructor University campus in Bremen.

{% include section.html %}

## Group leader

{% include list.html data="members" component="portrait" filter="role == 'principal-investigator'" %}

## Postdoctoral fellows and researchers

{% include list.html data="members" component="portrait" filter="role == 'postdoc' || role == 'researcher'" %}

## PhD students

{% include list.html data="members" component="portrait" filter="role == 'phd'" %}

## Technical staff

{% include list.html data="members" component="portrait" filter="role == 'technician'" %}

{% include section.html %}

## Join us

We welcome applications from motivated PhD students and postdocs, and from Constructor
University students looking for a BSc or MSc thesis project.
Please [get in touch]({{ "contact" | relative_url }}) by email.
