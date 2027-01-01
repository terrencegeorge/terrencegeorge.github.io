---
layout: page
title: MTH-205.4 — Algebra
description: TIFR Centre for Applicable Mathematics, Bangalore · January–June 2027
permalink: /teaching/algebra-2027/
nav: false
---

**Instructor** [Terrence George]({{ '/' | relative_url }}) · Office 210 · terrence at tifrbng dot res dot in  
**Classes** Meeting times and classroom to be announced.

[Course syllabus](https://www.math.tifrbng.res.in/en/academic/course/mth-205.4) · [Academic calendar](https://www.math.tifrbng.res.in/en/academic/academic-calendar) · [Lecture notes](#lecture-notes)

## Course outline

- **Groups.** Symmetries, permutations, group actions, quotient groups and the Sylow theorems.
- **Rings.** Ideals, the Chinese remainder theorem, polynomial rings and unique factorisation.
- **Modules.** Exact sequences, tensor products and the structure of finitely generated modules over a principal ideal domain.
- **Fields.** Field extensions and elementary Galois theory.

<details class="mb-4">
  <summary>A first question about symmetry</summary>
  <p class="mt-2">Label the vertices of a square 1, 2, 3, 4 in cyclic order. Which of the 24 permutations of the labels come from symmetries of the square? How can you tell by looking at the permutation?</p>
  <details>
    <summary>Hint</summary>
    <p>Choose the image of vertex 1. Where can vertex 2 go? Once you have made these two choices, how much freedom is left?</p>
  </details>
</details>

## Grading

The provisional breakdown is **30% assignments and recitation**, **30% midterm** and **40% final exam**. Solutions to bonus problems may improve the combined assignment and midterm score.

<details class="mb-4">
  <summary>Marks and letter grades</summary>
  <table class="table table-sm mt-2" style="color: inherit; max-width: 22rem;">
    <thead><tr><th scope="col">Marks out of 100</th><th scope="col">Grade</th></tr></thead>
    <tbody>
      <tr><td>95–100</td><td>O</td></tr>
      <tr><td>90–94</td><td>A+</td></tr>
      <tr><td>85–89</td><td>A</td></tr>
      <tr><td>75–84</td><td>B+</td></tr>
      <tr><td>65–74</td><td>B</td></tr>
      <tr><td>55–64</td><td>C</td></tr>
      <tr><td>50–54</td><td>P</td></tr>
      <tr><td>Below 50</td><td>F</td></tr>
    </tbody>
  </table>
</details>

## Books

- Serge Lang, *[Algebra](https://link.springer.com/book/10.1007/978-1-4613-0041-0)*, third edition. Springer.
- Paolo Aluffi, *[Algebra: Chapter 0](https://bookstore.ams.org/gsm-104/)*. American Mathematical Society.
- Michael Artin, *[Algebra](https://www.pearson.com/en-us/subject-catalog/p/algebra-classic-version/P200000006078)*, second edition. Pearson.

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

---

[← Back to teaching]({{ '/teaching/' | relative_url }})
