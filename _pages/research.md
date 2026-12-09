---
layout: page
permalink: /research/
title: research
description: Statistical predictability of chaos — computability, measure and dynamics.
nav: true
nav_order: 1
toc:
  sidebar: left
---

My Ph.D. at [UFPR](https://web.inf.ufpr.br/), with André Luís Vignatti, is organized around one question:

> **When are the statistics of chaos computable?**
> A chaotic system cannot be predicted trajectory by trajectory. Can its long-term statistics be computed by an algorithm with guaranteed precision — and if so, at what cost?

It is a computer science question about natural phenomena. Simulation is now the main way we study nature, and a simulation of a chaotic system cannot be trusted point by point. Conversely, "what can be predicted" only becomes a precise question once "predicted by an algorithm" is defined.

## The phenomenon

### A one-line equation

The logistic map models a population that grows when small and is held back when large:

$$
x_{n+1} = a\, x_n (1 - x_n), \qquad x_n \in [0, 1].
$$

For $$a = 2.8$$ every orbit settles on a fixed point. For $$a = 4$$ the orbit never settles: the rule is deterministic, but the behavior looks random. That is chaos.

### Trajectories are lost

Start two orbits at distance $$10^{-10}$$. They agree for about thirty steps and then become unrelated. At $$a = 4$$ the error roughly doubles at each step, so every iteration consumes one bit of the initial condition: predicting step $$n$$ to a fixed accuracy needs about $$n$$ correct bits of $$x_0$$, plus a constant. Step 1000 is computable in principle, but it requires a thousand correct digits that no measurement will ever provide.

### Statistics survive

Plot a histogram of $$100\,000$$ points of an orbit at $$a = 4$$ and it matches the arcsine density

$$
\rho(x) = \frac{1}{\pi \sqrt{x(1 - x)}}.
$$

The two orbits that disagreed after thirty steps produce the _same_ histogram. Birkhoff's ergodic theorem explains why: along a typical orbit, time averages converge to averages under an invariant measure $$\mu$$,

$$
\lim_{N \to \infty} \frac{1}{N} \sum_{n=0}^{N-1} g\big(T^n x\big) = \int g \, d\mu .
$$

The weather is unpredictable beyond a couple of weeks; the climate is stable.

## Changing the question

|            | Trajectory question                    | Statistical question                                         |
| ---------- | -------------------------------------- | ------------------------------------------------------------ |
| Target     | $$x_n = \,?$$                          | $$\int g\, d\mu = \,?$$                                      |
| Depends on | every digit of $$x_0$$ and the horizon | neither the starting point (almost every orbit) nor the time |
| Cost       | grows with the horizon                 | a fixed object: the invariant measure $$\mu$$                |

Chaos destroys trajectory prediction but can preserve statistical prediction. What remains is to know whether $$\mu$$ is _computable_.

### What computing the statistics means

The framework is computable analysis (Weihrauch, _Computable Analysis: An Introduction_, 2000):

- a **real number** $$x$$ is computable if an algorithm, given $$n$$, returns a rational within $$2^{-n}$$ of $$x$$ (e.g. $$\pi$$, $$e$$, $$\sqrt{2}$$; almost every real is not);
- a **function** $$f$$ is computable if it turns approximations of $$x$$ into approximations of $$f(x)$$ to any requested precision — in particular, every computable function is continuous;
- a **measure** $$\mu$$ is computable if an algorithm approximates $$\int g\, d\mu$$ to any precision, for test functions $$g$$ (computability in the weak topology);
- a **computable system** is a computable metric space with a computable map $$T$$, such as $$x \mapsto a x (1 - x)$$ with $$a$$ computable.

## Can a computer do it?

**Computers can lie.** Iterate the doubling map $$x \mapsto 2x \bmod 1$$ in double precision: every orbit reaches $$0$$ within at most 1074 steps (typically around 55), and the "simulated" histogram is a spike at zero — completely wrong. A computer has finitely many states, while chaos lives in infinitely many digits. Controlled precision (interval arithmetic, arbitrary precision) is the remedy, and shadowing rescues hyperbolic systems, but not the rest.

**Sometimes no computer gets it right.** At $$a = 4$$ the invariant density has a closed form and Monte Carlo converges to it. Yet there are computable parameters $$a$$ for which almost every orbit has the same limiting distribution, and _no_ algorithm can approximate it with guaranteed precision: simulating and histogramming converges to something no computer can certify (Rojas & Yampolsky, _How to lose at Monte Carlo_, 2019; _Ulam meets Turing_, 2024). More broadly, a computable system can have non-computable statistics — non-computable Julia sets for $$z^2 + c$$ (Braverman & Yampolsky, 2006), computable systems with no computable invariant measure (Galatolo, Hoyrup & Rojas) — while many "regular" SRB measures remain computable.

**Sometimes noise helps.** Sensitive dependence (chaos) and Turing-completeness (undecidability, as in the halting problem) are the two enemies of prediction. With small "natural" noise, Turing-completeness disappears and the invariant measure becomes efficiently computable, with tight space bounds — a Church–Turing thesis with bounded memory (Braverman, Grigo & Rojas, 2012; Braverman, Schneider & Rojas, _PRL_, 2015).

## What shapes the answer

**Fractals: where more precision barely helps.** When there are several possible outcomes, the boundary between their basins is often fractal. The fraction of initial conditions whose outcome is uncertain at precision $$\varepsilon$$ scales as

$$
f(\varepsilon) \sim \varepsilon^{\alpha}, \qquad \alpha = d - D_0,
$$

where $$d$$ is the dimension of phase space and $$D_0$$ the box-counting dimension of the boundary. A smooth boundary has $$\alpha = 1$$; fractal boundaries have $$\alpha < 1$$, so extra precision buys little. Attractors of contracting iterated function systems are computable; some Julia sets are not. Fractal dimension measures how much predictability is lost, and fractals are exactly where computability becomes fragile.

**Conservative systems: islands in a chaotic sea.** Without friction, volume is preserved (Liouville), so the invariant measure is known and computable. But phase space splits into regular KAM islands and a chaotic sea, and the statistics depend on where the orbit starts. For the standard map, nobody knows how to compute the area of the chaotic sea. Poincaré sections reduce conservative flows — pendulums, billiards, the three-body problem — to area-preserving maps of the plane.

## Research agenda

Seen from the other side, the Church–Turing thesis asks: _if nature only computes what is computable, which natural phenomena have computable long-term behavior?_ A chaotic system produces information at a fixed rate and sometimes simulates a computer, inheriting its undecidability. The tools are those of theoretical computer science: computability, complexity, randomness and learning.

1. **The computability frontier.** In mixed phase spaces, are the chaotic region and its area computable? For fractal basin boundaries, are the basin and the exponent $$\alpha$$ computable?
2. **The cost.** When the statistics are computable, how much time and memory does precision $$2^{-n}$$ cost, as a function of the Lyapunov exponent and the dimension? What happens in the zero-noise limit?
3. **Learned models** _(exploratory)_. A generative model with computable weights defines a computable measure. Which models provably approximate the invariant measure, and with how many parameters?

**Horizon:** Hamiltonian flows with two degrees of freedom — certified chaotic fraction, escape times and fractal basins. The restricted three-body problem is an example of this class.

### A ladder of models

Each rung validates the tools for the next: first where the answer is known, then where it is not.

| Model                     | Statistics                           | Role                         |
| ------------------------- | ------------------------------------ | ---------------------------- |
| Logistic, $$a = 4$$       | explicit (arcsine)                   | 1D benchmark                 |
| Logistic, special $$a$$   | non-computable                       | logical limit                |
| Contracting IFS           | computable fractal measure           | fractal benchmark            |
| Stadium, Sinai billiard   | uniform in $$(s, \sin\varphi)$$      | 2D benchmark: code & metrics |
| Bunimovich mushroom       | explicit volume fractions            | mixed phase-space benchmark  |
| Standard map              | unknown                              | first research target        |
| Hamiltonian flows         | unknown                              | via Poincaré sections        |

## In short

In chaos, predicting the trajectory is intractable, but the statistics can survive. A computer cannot always compute them: sometimes it lies, sometimes nobody can, and sometimes noise saves the day. The agenda is to find where that frontier lies, and at what cost, from maps of the interval to Hamiltonian flows.

## Key references

- K. Weihrauch. _Computable Analysis: An Introduction_. Springer, 2000.
- M. Braverman and M. Yampolsky. Non-computable Julia sets. _J. Amer. Math. Soc._ 19 (2006), 551–578.
- S. Galatolo, M. Hoyrup and C. Rojas. Dynamics and abstract computability: computing invariant measures. _Discrete Contin. Dyn. Syst._ 29 (2011).
- M. Braverman, A. Grigo and C. Rojas. Noise vs computational intractability in dynamics. _ITCS_, 2012.
- M. Braverman, J. Schneider and C. Rojas. Space-bounded Church–Turing thesis and computational tractability of closed systems. _Phys. Rev. Lett._ 115, 098701 (2015).
- C. Rojas and M. Yampolsky. How to lose at Monte Carlo: a simple dynamical system whose typical statistical behavior is non computable. _STOC_, 2020.
- C. Rojas and M. Yampolsky. Ulam meets Turing: constructing quadratic maps with non-computable SRB measures. arXiv:2501.00006, 2024.
- S. H. Strogatz. _Nonlinear Dynamics and Chaos_. 2nd ed., CRC Press, 2015.
