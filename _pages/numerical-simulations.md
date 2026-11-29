---
layout: page
title: Numerical simulations
permalink: /numerical-simulations/
description: Numerical simulations of a two-phase-field scheme coupled with the Navier-Stokes equations.
img: assets/img/ch-ns-simulation-thumb.jpg
nav: false
---

## Two fluids that do not mix

In my PhD, I study how two fluids that do not mix (like oil and water, for example) separate from each other. During this process, the fluids minimize their surface of contact, while their mass is of course preserved. This can be described by the **Cahn–Hilliard equation**, proposed in 1958 by two scientists, J. Cahn and J. Hilliard (fun fact: both of them are named John!). In the simulation on the left, three drops merge together into a single circular drop: the shape with the smallest surface for a given amount of fluid.

However, this dynamic changes in the presence of a kind of molecule: the **surfactant** (soap is an everyday example). When surfactants enter the system, the three drops can stay separate for the whole simulation! This is the case shown in the simulation on the right. The role and effect of surfactants are, however, not yet well understood: they are the subject of my PhD and the motivation of my research.

<div style="max-width: 942px; margin: 0 auto;">
  {% include video.liquid path="assets/video/surfactant-three-drops.mp4" poster="/assets/img/numerical-simulations/surfactant-three-drops.jpg" class="img-fluid rounded z-depth-1 d-block" controls=true caption="Left: the three drops merge into a single round drop. Right: with surfactants, they stay apart. Red and blue are the two fluids; the lines show the surfactant concentration." %}
</div>

## Surfactants gather at the interface

Surfactants alter the separation dynamics by positioning themselves at the interface between the two fluids. The classical example for the Cahn–Hilliard equation is **spinodal decomposition**, shown below. Starting from a heterogeneous mixture, the two fluids separate, forming larger and larger patterns, until they reach the equilibrium solution (not reached in the simulation below): just two regions, each occupied by one of the two fluids. In the simulation, the surfactant concentration is drawn as contour lines (black for high concentration, white for low concentration). Starting from a uniform random distribution over the domain, the surfactants track the interface, migrate towards it and settle around it.

<div style="max-width: 440px; margin: 0 auto;">
  {% include video.liquid path="assets/video/spinodal-decomposition.mp4" poster="/assets/img/numerical-simulations/spinodal-decomposition.jpg" class="img-fluid rounded z-depth-1 d-block" controls=true caption="Spinodal decomposition: the two fluids (red and blue) progressively separate, while the surfactants (lines) gather along the interface." %}
</div>

## Adding a flow

What if the fluids are carried by a flow, for example a current? During my PhD, I couple these equations with the **Navier–Stokes equations**, which describe the motion of fluids. Below, you can see five droplets rising under gravity, without and with surfactant molecules (left and right, respectively).

<div style="max-width: 1280px; margin: 0 auto;">
  {% include video.liquid path="assets/video/rising-bubbles.mp4" poster="/assets/img/numerical-simulations/rising-bubbles.jpg" class="img-fluid rounded z-depth-1 d-block" controls=true caption="Five droplets rising under gravity. Left: without surfactants. Right: with surfactants." %}
</div>

## Two droplets in a moving box

For a last video, consider two droplets in a closed box, with sparse surfactant molecules. Then add a velocity going from left to right along the top of the box, which drags the fluid around. Here's what happens!

<div style="max-width: 480px; margin: 0 auto;">
  {% include video.liquid path="assets/video/two-bubbles-cavity.mp4" poster="/assets/img/numerical-simulations/two-bubbles-cavity.jpg" class="img-fluid rounded z-depth-1 d-block" controls=true caption="Two droplets in a box whose top boundary drags the fluid from left to right." %}
</div>

My [research](/research/) page describes the finite-volume schemes I develop to simulate these equations.
