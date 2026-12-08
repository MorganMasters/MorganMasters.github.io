---
permalink: /
title: "Get the robots dirty!"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

I am a Ph.D. student in Electrical and Computer Engineering at UC Santa Cruz,
building field-robotics systems that keep an eye on things people cannot afford
to watch by hand — remote wireless sensor networks, working farms, and the
environments they sit in. I am co-advised by Dr. Steve McGuire (field robotics)
and Dr. Colleen Josephson (wireless sensing). I also work at the University of
Washington's Applied Physics Laboratory on physics-informed deep-learning visual
tracking for marine robotics.

My research question is a planning question: **given a limited budget of flight
time, sensor readings, or harvested energy, what should a field system spend it
on?** The answers are rooted in combinatorial optimization, from
traveling-salesman and next-best-view planning for robots to binary programs for
embedded schedulers. Two projects carry that work:

+ **[BirdsEye](/publication/2026-09-24-birdseye)** moves image annotation out of
  the lab and into the field. An operator geotags targets with RTK positioning,
  and a low-cost UAV turns a single flight into a supervised training dataset
  for robotic vision models, with a 3.3× cut in labeling labor. Published in
  [*Remote Sensing*](https://www.mdpi.com/2072-4292/18/24/4243) (2026); it won the
  [ACM SIGBED Student Research Competition at ESWEEK 2025](/posts/2025/09/sigbed-src-champion/)
  and reached the [finals of the Farm Robotics Challenge & Academy 2026](/posts/2026/08/frc-2026-finalist/).
+ **[Thimble](/publication/2026-11-11-thimble)** decides how batteryless sensor
  nodes store and spend harvested energy. It models a node's data-dependent
  workload as a Markov chain over tasks and remaps tasks to capacitors at run
  time; in simulation on recorded harvesting traces, it delivers 22–29% higher
  throughput than a static plan when the energy source runs low. Joint
  first-author work with John Madden, under review at
  [ACM SenSys 2027](/posts/2026/11/thimble-sensys27/).

Ongoing threads apply the same question to compressive-sensing schemes that
subsample oversized environmental sensor arrays without losing state-estimation
accuracy, and to choosing the set of views that best trains novel view synthesis
methods.

Before UC Santa Cruz: M.S. in Applied Mathematics (University of Washington,
2019, with Dr. J. Nathan Kutz) and B.S. degrees in Physics & Mathematics and in
Materials Science & Engineering (Iowa State University, 2018, advised by Dr.
Paul C. Canfield).

## Recent news

<ul>
{% for post in site.posts limit: 3 %}
  <li>
    <strong>{{ post.date | date: "%B %Y" }}</strong> —
    <a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a>
  </li>
{% endfor %}
</ul>

[All news &rarr;](/news/)
