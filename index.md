---
layout: home
title: 🏠 Home
nav_exclude: false
nav_order: 1
seo:
  type: Course
  name: Modeling and Data Analysis
---

# {{ site.tagline }}
{: .mb-2 }
{% if site.description != '' %}{{ site.description }}
{: .fs-6 .fw-300 }
{% endif %}

{% assign instructors = site.staffers | where: 'role', 'Instructor' %}
{% for staffer in instructors %}{% include staffer.html staffer=staffer nobio='true' %}{% endfor %}

{{ site.course_vars.quarter }}
{: .label .label-blue .course-badge }

<a href="{{ site.course_vars.building_map }}" target="_blank" rel="noopener">{{ site.course_vars.building }} &#x2197;</a>
{: .label .label-blue .course-badge }

{{ site.course_vars.timings }}
{: .label .label-blue .course-badge }


{% comment %} Important info & reminders: edit _data/notices.yml {% endcomment %}

{% include notices.html %}

<div class="two-col two-col-wide" markdown="1">
<div markdown="1">

## Discussion Sections

All sections meet on **Mondays**.

* **11-11:50am** @ Solis 109 · TA: TBD
* **12-12:50pm** @ Solis 109 · TA: TBD
* **3-3:50pm** @ Solis 110 · TA: TBD
* **4-4:50pm** @ Solis 110 · TA: TBD

</div>
<div markdown="1">

## Office Hours

{% comment %} Office-hours grid, built from the rows tagged `group: hours` in _schedules/weekly.md {% endcomment %}

{% include hours.html %}

</div>
</div>

## Course Calendar

{% comment %} One row per week: edit _data/calendar.yml {% endcomment %}

{% include calendar.html %}
