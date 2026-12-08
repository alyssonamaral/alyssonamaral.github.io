---
layout: post
title: hello, world
date: 2026-12-08 12:00:00-0300
description: first post
tags: meta
categories:
related_posts: false
---

This is where I will write about machine learning, math, and whatever else I am thinking about.

Since a lot of it will involve math, here is a quick check that equations render. The Bellman optimality equation, which shows up all over reinforcement learning, reads

$$
Q^*(s, a) = \mathbb{E}\left[ r + \gamma \max_{a'} Q^*(s', a') \,\middle|\, s, a \right],
$$

where $$\gamma \in [0, 1)$$ is the discount factor.
