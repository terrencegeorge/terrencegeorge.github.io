---
layout: page
title: MTH-205.4 — Algebra
description: TIFR Centre for Applicable Mathematics, Bangalore · January–June 2027
permalink: /teaching/algebra-2027/
nav: false
---

**Instructor** [Terrence George]({{ '/' | relative_url }}) · Office 210 · terrence at tifrbng dot res dot in  
**Classes** Mondays and Thursdays, 11:00 am–12:30 pm  
**First class** Monday, 4 January 2027  
**Location** TBD

[Homework](#homework) · [Grading scheme](#grading) · [Books](#books) · [Academic calendar](https://www.math.tifrbng.res.in/en/academic/academic-calendar)

<h2 id="lecture-notes">Lecture notes</h2>

{% assign notes = site.static_files | where_exp: "file", "file.path contains '/assets/pdf/algebra-2027/'" | where: "extname", ".pdf" | sort: "name" %}
{% if notes.size > 0 %}
<ul>
  {% for note in notes %}
  <li><a href="{{ note.path | relative_url | escape }}">{{ note.basename | replace: '--', ' — ' | replace: '-', ' ' | replace: '_', ' ' | escape }}</a> (PDF)</li>
  {% endfor %}
</ul>
{% else %}
<p>Notes for individual lectures will appear here as they become available.</p>
{% endif %}

<h2 id="homework">Homework</h2>

You are encouraged to collaborate on homework, but you must write up your own solutions. On each submission, list the names of everyone you worked with.

{% assign homework = site.static_files | where_exp: "file", "file.path contains '/assets/pdf/algebra-2027-homework/'" | where: "extname", ".pdf" | sort: "path" %}
<table class="table table-sm" aria-label="Homework and deadlines" style="color: inherit;">
  <thead><tr><th scope="col">Homework</th><th scope="col">Deadline</th></tr></thead>
  <tbody>
    {% for sheet in homework %}
      {% assign parts = sheet.path | remove_first: '/assets/pdf/algebra-2027-homework/' | split: '/' %}
      {% assign fields = sheet.basename | split: '--Due-' %}
      {% assign title = fields | first %}
      {% assign key = title %}
      {% if parts.size > 1 %}
        {% assign key = parts | first %}
        {% unless title == key %}{% assign title = key | append: ' — ' | append: title %}{% endunless %}
      {% endif %}
      {% assign file_date = fields[1] | default: '' | replace: '-', ' ' | replace: '_', ' ' %}
      {% assign deadline = site.data.algebra_2027_deadlines[key] | default: file_date %}
      <tr>
        <td><a href="{{ sheet.path | relative_url | escape }}">{{ title | replace: '-', ' ' | replace: '_', ' ' | escape }}</a> (PDF)</td>
        <td>{{ deadline | default: '—' | escape }}</td>
      </tr>
    {% else %}
      <tr><td colspan="2">No homework has been posted yet.</td></tr>
    {% endfor %}
  </tbody>
</table>

<h2 id="grading">Grading scheme</h2>

**20% homework** · **10% quizzes** · **30% midterm** · **40% final exam**

There will be six in-class quizzes. We will drop your lowest score and count the other five equally.

Solutions to bonus problems can improve your combined homework and midterm score.

Letter grades follow the cutoffs from [Nishant Chandgotia’s 2026 Algebra course](https://nishantchandgotia.github.io/Teaching/2026_TIFR_January/Algebra.html).

<table class="table table-sm" aria-label="Letter grades by marks out of 100" style="color: inherit; max-width: 32rem;">
  <thead>
    <tr><th scope="col">Marks</th><th scope="col">Grade</th><th scope="col">Marks</th><th scope="col">Grade</th></tr>
  </thead>
  <tbody>
    <tr><td>95–100</td><td>O</td><td>65–74</td><td>B</td></tr>
    <tr><td>90–94</td><td>A+</td><td>55–64</td><td>C</td></tr>
    <tr><td>85–89</td><td>A</td><td>50–54</td><td>P</td></tr>
    <tr><td>75–84</td><td>B+</td><td>Below 50</td><td>F</td></tr>
  </tbody>
</table>

I reserve the right to modify the grading scheme, but no change will lower any student’s final grade.

<h2 id="books">Books</h2>

- Serge Lang, *[Algebra](https://link.springer.com/book/10.1007/978-1-4613-0041-0)*, third edition. Springer.
- Paolo Aluffi, *[Algebra: Chapter 0](https://bookstore.ams.org/gsm-104/)*. American Mathematical Society.
- Michael Artin, *[Algebra](https://www.pearson.com/en-us/subject-catalog/p/algebra-classic-version/P200000006078)*, second edition. Pearson.

---

[← Back to teaching]({{ '/teaching/' | relative_url }})
