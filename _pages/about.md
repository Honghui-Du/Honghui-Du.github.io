---
permalink: /
title: "Honghui Du — computational mechanics and differentiable simulation"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---


Read about my [research](/research/) in computational mechanics, scientific machine learning, and differentiable simulation.

## Biography
------
I am a third-year Ph.D. student at the University of Minnesota-Twin Cities, working under the supervision of Prof. [<span style="color:#1A0DAB;">Qizhi He</span>](https://scholar.google.com/citations?user=lZ4PEUAAAAAJ&hl=en)
. My research interests include **scientific machine learning**, **AI for physics-based modeling**, and **computer graphics**. My current work focuses on developing **GPU-accelerated** and **differentiable** methods for computational mechanics, real time simulation and PDE solving. I aim to integrate physical simulations with **deep learning** frameworks to enable efficient and **data-driven** solutions with application in physics-based real-world and **large-scale** engineering problems (fluid, soft-body, geophysics simulation, material identification, and geohazards forecasting). Please check the  <a href="/publications/">Publications</a> page for more information.

Before pursuing my Ph.D., I earned my Master's degree in Engineering Mechanics from Xiamen University in June 2022, where I conducted research on theoratical foundation of particle based numerical methods under the guidance of Prof. [<span style="color:#1A0DAB;">Dongdong Wang</span>](https://www.researchgate.net/profile/Dongdong-Wang-15).

In addition, I am always active in exploring more fields (including LLM fine tuning, transformers, interactive simulation, 3D reconstruction...), please check <a href="/portfolio/">Portfolio</a> page for the projects listed.

<div class="two-columns">
  <div class="column">
    <h2>Interests</h2>
    <ul>
      <li><i class="fas fa-laptop-code icon-pad-right"></i>GPU-accelerated Physical Simulation</li>
      <li><i class="fas fa-laptop-code icon-pad-right"></i>Computational Mechanics</li>
      <li><i class="fas fa-laptop-code icon-pad-right"></i>Scientific Machine Learning</li>
      <li><i class="fas fa-laptop-code icon-pad-right"></i>Computational Mechanics</li>
      <li><i class="fas fa-laptop-code icon-pad-right"></i>Differentiable Programming</li>
    </ul>
  </div>
  <div class="column">
    <h2>Education</h2>
    <ul>
      <li>
        <i class="fas fa-graduation-cap icon-pad-right"></i>Ph.D. at University of Minnesota-Twin Cities, 2022 - Present<br>
      </li>
      <li>
        <i class="fas fa-graduation-cap icon-pad-right"></i>M.Sc. at University of Minnesota-Twin Cities, 2024 - 2026<br>
      </li>
      <li>
        <i class="fas fa-graduation-cap icon-pad-right"></i>M.Sc. at Xiamen University, 2022<br>
      </li>
      <li>
        <i class="fas fa-graduation-cap icon-pad-right"></i>B.Sc. at Chongqing Jiaotong University, 2019<br>
      </li>
    </ul>
  </div>
</div>


## Preprints
------
{% for paper in site.publications reversed %}{% if paper.layout == "preprint" %}
- [{{ paper.title }}]({{ paper.url | relative_url }}) · [PDF]({{ paper.pdf | relative_url }}) · [SSRN]({{ paper.paper_url }})
{% endif %}{% endfor %}

## Work Experience
------

<ul>
  <li>
    <b>Google LLC</b> — Software Engineer Intern, Image Search Team <span style="float:right; color:#555;">Aug 2025 – Nov 2025</span>
  </li>
  <li>
    <b>Meta Platforms, Inc</b> — Software Engineer (ML) Intern, Marketplace Integrity Team <span style="float:right; color:#555;">May 2025 – Aug 2025</span>
  </li>
  <li>
    <b>Pasteur Labs &amp; ISI</b> — Simulation Intelligence Intern <span style="float:right; color:#555;">Feb 2025 – May 2025</span>
  </li>
</ul>


## Academic & Volunteer Service
------
**<font size=3>Reviewer</font>**: <font size=3>Applied Intelligence; Computers and Mathematics with Applications; Numerical Heat Transfer, Part B: Fundamentals; International Conference on Computer Science and Application Engineering</font> 

---
