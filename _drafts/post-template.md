---
layout: post
title: post title
date: 2026-01-01 12:00:00-0300
description: one-line summary shown in the blog list
tags: machine-learning
categories:
related_posts: false
toc:
  sidebar: left # optional table of contents; delete these two lines if not needed
---

<!--
HOW TO PUBLISH: copy this file to _posts/ named YYYY-MM-DD-some-slug.md,
fix the date in the header above, write, then commit and push.
Files in _drafts/ are never published.
-->

## Writing math (MathJax / LaTeX)

Inline math uses double dollars inside a paragraph: $$ f(x) = \sigma(Wx + b) $$.

Display math goes in its own paragraph:

$$
\mathcal{L}(\theta) = -\sum_{i=1}^{n} \log p_\theta(x_i)
$$

Numbered equations with references:

\begin{equation}
\label{eq:update}
\theta_{t+1} = \theta_t - \eta \nabla_\theta \mathcal{L}(\theta_t)
\end{equation}

Equation \eqref{eq:update} is plain gradient descent.

## Code

```python
import torch
x = torch.randn(3, 3)
```

## Images

Put the file in assets/img/ and use:
![description](/assets/img/your-image.png)
