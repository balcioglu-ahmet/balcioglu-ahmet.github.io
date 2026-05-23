---
layout: paper
title: "ILB"
permalink: /identifiable-latent-bandits/
hide_masthead: true
paper_title: "Identifiable Latent Bandits"
description: "Leveraging observational data for personalized decision-making"
paper_authors:
  - name: "Ahmet Zahid Balcıoğlu"
    url: "/"
  - name: "Newton Mwai"
    url: "https://newtonmwai.github.io"
  - name: "Emil Carlsson"
    url: "https://e-carlsson.github.io"
  - name: "Fredrik D. Johansson"
    url: "https://www.healthyai.se"
paper_links:
  - label: "arXiv"
    url: "https://arxiv.org/abs/2407.16239"
    icon: "ai ai-arxiv"
  - label: "OpenReview"
    url: "https://openreview.net/forum?id=SvkZ76wKpu"
    icon: "fas fa-comment-alt"
  - label: "Code"
    url: "https://github.com/Healthy-AI/identifiable-latent-bandits-public"
    icon: "fab fa-github"
paper_sections:
  - id: "tldr"
    image:
      src: "/assets/papers/identifiable-latent-bandits/images/ilb-illustration.png"
      alt: "Identifiable latent bandits learn a latent variable model offline and use it online to choose actions."
      caption: 'Identifying the best treatment for a new patient using ILB. <a href="#offline">Offline</a>, we learn a provably identifiable latent variable model (LVM), assumed known a priori in previous latent bandit algorithms. <a href="#online">Online</a>, we apply a decision-making algorithm making use of the LVM.'
    tldr:
      label: "TL;DR"
      text: >
        We propose a way to learn nonlinear latent variable models (LVMs) for latent bandits and show that the learned representation is identifiable enough for decision-making. This leads to bandit algorithms that improve over purely online bandits and offline regression baselines in treatment environments.
  - title: "Abstract"
    paragraphs:
      - >
        Sequential decision-making algorithms such as multi-armed bandits can find optimal personalized decisions, but are notoriously sample-hungry. To combat this, latent bandits offer rapid exploration and personalization beyond what context variables alone can offer, provided that a latent variable model of problem instances can be learned consistently. However, existing works give no guidance as to how such a model can be found.
      - >
        In this work, we propose an identifiable latent bandit (ILB) framework that leads to optimal decision-making with a shorter exploration time than classical bandits by learning from historical records of decisions and outcomes. Our method is based on nonlinear independent component analysis that provably identifies representations from observational data sufficient to infer optimal actions in new bandit instances.
      - >
        Identifiable latent bandits use observational histories from previous instances to learn the hidden structure shared across individuals. The learned representation is then used online to infer a new instance's latent state from repeated contexts and choose actions with less exploration. We verify this strategy in simulated and semi-synthetic environments, showing substantial improvement over online and offline learning baselines when identifying conditions are satisfied.
  - title: "Contributions"
    cards_layout: "scroll"
    cards:
      - label: "1"
        title: "Learning latent bandit models"
        text: "We introduce identifiable latent bandits, ILB, the first family of latent bandit algorithms that recover a continuous vector-valued latent state without requiring the latent variable model (LVM) to be known a priori."
      - label: "2"
        title: "Mean-contrastive representation learning"
        text: " We build on nonlinear independent component analysis (ICA) for identifiable representations and introduce mean-contrastive learning and use it to provably learn the LVM."
      - label: "3"
        title: "Identifiability guarantees"
        text: "We prove that this framework is partially identifiable to a degree sufficient for optimal decision-making and propose three algorithms that exploit the latent variable model for personalized sequential decision-making in the regret minimization setting."
      - label: "4"
        title: "Sample-efficiency"
        text: "Our experiments show that, when identifying conditions hold, our algorithms improve over online bandits and offline regression baselines in synthetic and semi-synthetic treatment environments."
  - title: "Motivation"
    description: "For many chronic diseases, treatment is individualized and sequential: patients go through a long process of trying different options over time: <br><strong>How can we use observational data to shorten treatment times?</strong>"
    cards:
      - label: "Why latent bandits?"
        title: "Context alone is not enough"
        text: "A single observed context can be noisy and incomplete. The optimal action may depend on a stable latent state that only becomes clear across repeated observations."
      - label: "Why identifiability?"
        title: "Many latent models fit the same data"
        text: "A learned latent model must recover the structure needed for decisions, not just reconstruct observations. We specify the conditions under which this recovery is possible."
      - label: "Why observational data?"
        title: "Exploration is expensive"
        text: "Historical decisions and outcomes can warm-start personalization, reducing the amount of online exploration required for a new instance."
  - id: "offline"
    title: "Offline Data: Identifiability & Estimation"
    paragraphs:
      - >
        The offline stage learns an inverse emission model. Contexts are generated by a smooth injective emission function applied to a noisy latent state. We train a feature extractor <code>f</code> with a mean-contrastive objective: given a context observation, predict which historical instance generated it.
      - >
        Once this feature extractor is learned, repeated contexts from an instance can be averaged in representation space to estimate the latent state. A reward model is then fit from inferred latent states and observed rewards, giving action-value estimates for online decision-making.
    figures_layout: "stack"
    figures:
      - src: "/assets/papers/identifiable-latent-bandits/images/ilb-assumptions.png"
        alt: "Structural causal model for identifiable latent bandits."
        caption: "The assumed causal structure for a problem instance: a stable latent state generates noisy time-varying states and contexts, while actions and latent state determine rewards."
        size: "compact"
      - src: "/assets/papers/identifiable-latent-bandits/images/theorem-inverse-emission.png"
        alt: "Theorem: identifiability of inverse emission function."
        caption: "The learned feature extractor recovers the inverse emission function up to an invertible affine transformation."
  - id: "online"
    title: "Online Decision-Making"
    paragraphs:
      - >
        At test time, the learned offline model turns a new instance's observed contexts into an estimate of its latent state. The online algorithms then use this latent-state estimate with the learned reward model to choose actions, so personalization can start from structure learned across previous instances instead of from scratch.
      - >
        The methods differ in how much online evidence they use. CPG is the simplest plug-in method, FPG refines the latent-state estimate using observed rewards, and FPG-TS samples from the posterior to keep exploration when the learned model is uncertain or biased.
    cards:
      - label: "CPG"
        title: "Context posterior greedy"
        text: "Uses the average learned representation of observed contexts to estimate the latent state, then acts greedily under the offline reward model."
      - label: "FPG"
        title: "Full posterior greedy"
        text: "Refines the latent-state estimate using both context history and observed rewards, making it more adaptive when the representation is biased."
      - label: "FPG-TS"
        title: "Exploratory posterior sampling"
        text: "Samples reward means under the posterior to trade off fast personalization with recovery from uncertainty or misspecification."
    figures:
      - src: "/assets/papers/identifiable-latent-bandits/images/theorem-cpg-regret.png"
        alt: "Theorem: context posterior greedy regret bound."
        caption: "Theorem 3.5: when model error is small enough to separate the best arm, context posterior greedy has regret independent of the horizon."
        size: "medium"
  - title: "Experiments"
    paragraphs:
      - >
        In synthetic and semi-synthetic Alzheimer's disease treatment environments, identifiable latent bandits converge faster than fully online bandits and avoid much of the bias seen in direct regression baselines when the identifying assumptions hold.
      - >
        The experiments also map the limitations: as latent-state noise, context noise, out-of-distribution shift, or the number of arms increases, the tradeoff between fast offline transfer and unbiased online exploration becomes more visible.
    figures:
      - src: "/assets/papers/identifiable-latent-bandits/images/results-synthetic.png"
        alt: "Synthetic environment cumulative regret results."
        caption: "Synthetic environment: learned latent bandits approach oracle behavior and improve over online-only and regression baselines."
      - src: "/assets/papers/identifiable-latent-bandits/images/results-adcb.png"
        alt: "ADCB cumulative regret results."
        caption: "ADCB treatment simulator: learned latent models accelerate personalization in a semi-synthetic healthcare setting."
      - src: "/assets/papers/identifiable-latent-bandits/images/results-ood.png"
        alt: "Out-of-distribution cumulative regret results."
        caption: "Out-of-distribution shifts reveal where adaptive latent-state inference becomes important."
      - src: "/assets/papers/identifiable-latent-bandits/images/results-emission-noise.png"
        alt: "Context emission noise cumulative regret results."
        caption: "Increasing context noise stresses the learned latent variable model and highlights the benefit of adaptive variants."
  - title: "Conclusion"
    paragraphs:
      - >
        The central message is that latent bandits do not need to assume their latent variable model is known in advance. Under identifiable structure, the model can be learned from observational histories and then used to reduce online exploration for future personalized decisions.
    items:
      - >
        Identifiability is used for decision-making, not merely representation recovery.
      - >
        The affine ambiguity in the learned representation is harmless once the reward model is fit in the same representation.
      - >
        Offline data can make sequential personalization much faster, but online exploration remains valuable when the learned latent model is biased or extrapolating.
paper_bibtex: |
  @article{balcioglu2026identifiable,
    title   = {{Identifiable Latent Bandits}: Leveraging observational data for personalized decision-making},
    author  = {Balc{\i}o{\u{g}}lu, Ahmet Zahid and Mwai, Newton and Carlsson, Emil and Johansson, Fredrik D.},
    journal = {Transactions on Machine Learning Research},
    year    = {2026},
    url     = {https://openreview.net/forum?id=SvkZ76wKpu}
  }
---
