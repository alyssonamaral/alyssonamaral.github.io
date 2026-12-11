---
layout: about
title: about
permalink: /
subtitle: Senior Data Scientist at <a href='https://www.signifyd.com/'>Signifyd</a> · Ph.D. student in Computer Science at <a href='https://web.inf.ufpr.br/'>UFPR</a>

profile:
  align: right
  image: prof_pic.jpg # replace assets/img/prof_pic.jpg with your photo
  image_circular: false # crops the image to make it circular
  more_info: >
    <p><a href='mailto:alysson.amaral@ufpr.br'>alysson.amaral@ufpr.br</a></p>

selected_papers: false # rendered in the body below, to control section order
social: false # social icons are in the navbar (top-left) instead

# news, selected papers and latest posts are rendered in the body below (in that order);
# the layout's own sections are disabled, but their settings are still read by the includes.
announcements:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a Senior Data Scientist at [Signifyd](https://www.signifyd.com/) and a Ph.D. student in Computer Science at the [Federal University of Paraná (UFPR)](https://web.inf.ufpr.br/), advised by André Luís Vignatti.

My Ph.D. research is on the **statistical predictability of chaos**. A chaotic system cannot be predicted trajectory by trajectory, yet its long-term statistics are often perfectly stable. I study when those statistics can be computed by an algorithm with guaranteed precision, and at what cost, drawing on computable analysis, ergodic theory and dynamical systems, from maps of the interval to area-preserving maps and Hamiltonian flows. More on the [research](/research/) page.

<div markdown="0">
  <h2><a href="{{ '/news/' | relative_url }}" style="color: inherit">news</a></h2>
  {% include news.liquid limit=true %}

  <h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">selected publications</a></h2>
  {% include selected_papers.liquid %}

  <h2><a href="{{ '/blog/' | relative_url }}" style="color: inherit">latest posts</a></h2>
  {% include latest_posts.liquid %}
</div>
