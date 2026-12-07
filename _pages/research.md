---
layout: page
title: Research
permalink: /research/
description: PhD research, and research projects beyond my PhD.
nav: false
---

## PhD {#phd}

My PhD at CMAP (École Polytechnique) focuses on finite-volume numerical methods for the **Cahn-Hilliard-Navier-Stokes system with surfactants** — a multiphysics model describing two immiscible fluids (such as water and air) whose interface is modified by surfactant molecules.

My work combines three aspects: the construction of a mathematical model that captures the physics of the problem while being well-posed and numerically stable, the theoretical numerical analysis of the schemes, and their implementation. I first consider the system of two coupled Cahn-Hilliard equations that describes the separation of the two fluids in the presence of surfactants. I discretize it with two finite-volume methods, a *two-point flux approximation (TPFA)* scheme and a *discrete duality finite volume (DDFV)* scheme, and I carry out the numerical analysis and implementation of both. 

The main result of my thesis is a proof of convergence of the DDFV scheme for this system, which also yields the existence of weak solutions to the continuous problem (see [my preprint](/publications/#castellano2026convergence)). This is the first convergence result for any numerical method applied to this system, and the first existence result for the continuous problem.

In the last part of my thesis, I couple the two Cahn-Hilliard equations with the Navier-Stokes equations in the DDFV framework, to capture the evolution of the mixture and of the surrounding flow. For this coupled scheme, I prove energy dissipation and the existence of discrete solutions, and I derive a priori estimates. See my [numerical simulations](/numerical-simulations/) of the resulting two-phase flows.

## Beyond my PhD {#beyond-my-phd}

<div class="row row-cols-1 mt-3">
  <div class="col mb-4">
    <div class="card h-100">
      <div class="card-body">
        <h5 class="card-title">SEMES — Clima-Tek</h5>
        <h6 class="card-subtitle mb-2 text-muted">Semaine d'étude maths, entreprises et société</h6>
        <p class="card-text">
          During the SEMES week, I worked with other PhD students on a project proposed by A. Pinet, A. Mohamed Houmed and I. Oubarka, in collaboration with <strong>Clima-Tek</strong>. The project consisted in developing a simplified 2D+1D ocean transport model for marine carbon dioxide removal via ocean alkalinity enhancement (OAE). The model couples an implicit finite-volume scheme for 1D vertical advection-diffusion with a 2D Lagrangian transport of alkalinity particles (ECCO-Darwin/LLC270 currents, via OceanParcels).
        </p>
      </div>
    </div>
  </div>
  <div class="col mb-4">
    <div class="card h-100">
      <div class="card-body">
        <h5 class="card-title">Electrostatic modeling of microelectrode arrays</h5>
        <h6 class="card-subtitle mb-2 text-muted">Internship, Inria Paris</h6>
        <p class="card-text">
          During a two-month internship at Inria Paris, supervised by Damiano Lombardi and Muriel Boulakia, I implemented models of the propagation of the electric potential in cardiomyocyte tissue on a microelectrode array (MEA) device, including a thin fibronectin adhesion layer between the cells and the electrodes. I compared models with and without this layer under several boundary conditions and ionic models (a linear ionic term, then the Mitchell-Schaeffer model), using operator splitting in time (implicit Euler, then BDF2) and P1 finite elements in space, in FreeFem++. The conductivity of the adhesion layer turned out to have a considerable effect on the potential measured at the electrodes.
          <a href="/assets/pdf/inria-internship-report-2022.pdf">Read the internship report</a> (PDF, in French).
        </p>
      </div>
    </div>
  </div>
  <div class="col mb-4">
    <div class="card h-100">
      <div class="card-body">
        <h5 class="card-title">Brain transcriptomics &amp; epigenetics in Autism Spectrum Disorder</h5>
        <h6 class="card-subtitle mb-2 text-muted">Master's project, University of Trento — poster, SIBBM 2021</h6>
        <p class="card-text">
          With Mario Lauria (Dept. of Mathematics, University of Trento / Microsoft Research–University of Trento COSBI Centre), I investigated whether brain transcriptional and epigenetic signals are associated with Autism Spectrum Disorder, using a public RNA expression dataset (GEO GSE38609, 36 samples from the cerebellum and occipital region). I combined unsupervised methods (PCA, the rank-based SCUDO method) with supervised ones (Random Forest, LASSO) to characterize gene-expression differences between ASD and control groups. I presented the results as a poster at SIBBM, Frontiers in Molecular Biology (2021).
        </p>
      </div>
    </div>
  </div>
</div>
