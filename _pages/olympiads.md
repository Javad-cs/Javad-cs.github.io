---
layout: page
permalink: /olympiads/
title: olympiads
nav: true
nav_order: 4
---


<style>
.math-term {
  position: relative;
  display: inline;
}

.math-term button {
  background: none;
  border: 0;
  border-bottom: 1px dotted;
  padding: 0;
  font: inherit;
  color: inherit;
  cursor: help;
}

.math-definition {
  display: none;
  position: absolute;
  top: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%);
  width: 280px;
  max-width: 80vw;
  padding: 12px 15px;
  background: var(--global-bg-color);
  color: var(--global-text-color);
  border: 1px solid var(--global-divider-color);
  border-radius: 8px;
  box-shadow: 0 4px 18px rgba(0,0,0,0.25);
  font-size: 0.85rem;
  line-height: 1.5;
  text-align: left;
  z-index: 1000;
}

.math-term button[aria-expanded="true"] + .math-definition,
.math-term button:focus-visible + .math-definition {
  display: block;
}

@media (hover: hover) {
  .math-term:hover .math-definition {
    display: block;
  }
}

.math-definition small {
  display: block;
  margin-top: 8px;
  opacity: 0.65;
}

@media (max-width: 600px) {
  .math-definition {
    position: fixed;
    left: 50%;
    top: auto;
    bottom: 24px;
    width: 300px;
  }
}
</style>

Before university, I competed in national and international mathematics olympiads. One reason I found math olympiads particularly attractive was developing what I recently learned to call <span class="math-term"><button type="button" aria-expanded="false" aria-describedby="srl-definition" onclick="this.setAttribute('aria-expanded', this.getAttribute('aria-expanded') !== 'true')" onblur="this.setAttribute('aria-expanded', 'false')">metacognitive regulation</button><span class="math-definition" id="srl-definition" role="tooltip"><strong>Metacognitive regulation</strong><br>The active control you use to plan, monitor, and adjust your own thinking and learning as you work on a task.<small>Definition from Google AI</small></span></span> and <span class="math-term"><button type="button" aria-expanded="false" aria-describedby="ae-definition" onclick="this.setAttribute('aria-expanded', this.getAttribute('aria-expanded') !== 'true')" onblur="this.setAttribute('aria-expanded', 'false')">adaptive expertise</button><span class="math-definition" id="ae-definition" role="tooltip"><strong>Adaptive expertise</strong><br>The ability to solve familiar problems efficiently while flexibly inventing or adjusting methods for new, unfamiliar situations.<small>Definition from Google AI</small></span></span>. Below are some of my results from mathematics olympiads and competitions:

| Award | Competition | Year |
| :--- | :--- | :--- |
| 🎖️ **Honorable Mention** | International Mathematical Olympiad (IMO), Oslo | 2022 |
| 🥇 **Gold Medal** | National Olympiad in Mathematics, Azerbaijan | 2022 |
| 🥉 **Bronze Medal** | International Zhautykov Olympiad (IZHO) | 2022 |
| 🎖️ **Honorable Mention** | International Mathematical Olympiad (IMO) | 2021 |
| 🏆 **Third Place** | European Mathematical Cup | 2021 |
| 🎖️ **Honorable Mention** | Balkan Mathematical Olympiad (BMO) | 2021 |
