---
layout: page
title: Nearby Galaxies
description: the dwarf galaxies around us and our spiral neighbor, the Andromeda galaxy
img: assets/img/Local_Group_and_nearest_galaxies.jpg
importance: 2
category: work
giscus_comments: true
---

<strong>Dwarf galaxies</strong>

The satellite dwarf galaxies orbiting the Milky Way are really old, and nearly all of them started forming stars more than 10 billion years ago. They’re small and faint, but packed with clues about how stellar systems and their chemical elements formed in the early cosmos. Because of their distance, it’s hard to get spectra for all their stars. That’s why the Subaru Prime Focus Spectrograph <a href="https://pfs.naoj.org/" target="_blank">(PFS)</a>, now collecting thousands of spectra at once, is such a big step forward. Still, most of what we have to work with right now is photometry. In a recent study, <a href="https://iopscience.iop.org/article/10.3847/1538-4357/ade679" target="_blank">Hong et al. (2025)</a> used well-calibrated imaging from Subaru’s Hyper Suprime-Cam (HSC) to estimate the iron and magnesium content of stars in four dwarf galaxies: Fornax, Sculptor, Ursa Minor, and Draco. We used the broad g and i bands together with a narrow-band filter called NB515, which is sensitive to magnesium and also helps us tell their giant stars apart from foreground Milky Way dwarfs.

☝🏻 Wait, let me tell you a bit more about the science. In the early phases of these galaxies, massive stars exploded as core-collapse supernovae (CCSNe), enriching their surroundings with magnesium (and other α-elements) along with some iron. Later, white dwarfs in binary systems started exploding as Type Ia SNe, which make lots of iron but very little magnesium. So the magnesium-to-iron ratio starts to drop, and by comparing it with the iron-to-hydrogen ratio, we can get a rough idea of how star formation proceeded.

To estimate abundances from large photometric datasets, we used DEIMOS spectra to train a machine learning model (specifically, a random forest), which was then applied to the photometric data. The results not only agree with previous spectroscopic studies in the central regions of these galaxies, but also trace chemical trends out into the outskirts. And each galaxy has its own story: Fornax kept forming stars for a long time, Sculptor was quicker, and Ursa Minor and Draco seem to have had brief, intense bursts. This suggests that photometry can tell us a lot! Of course, fully reconstructing the detailed star formation history still requires chemical evolution modeling and high-resolution spectroscopy, but this work offers a promising foundation. Curious? Check out<a href="https://iopscience.iop.org/article/10.3847/1538-4357/ade679" target="_blank"> Hong et al. (2025)</a> 🔭

{% comment %}
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/dw1.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/dw2.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/dw3.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    <strong>Left</strong> Top panel shows the distributions of [Fe/H], [Mg/H], and [Mg/Fe] in the spectroscopic training sample. <br> The bottom two panels show the abundance estimates for the test and photometric sample. <br>
    <strong>Middle</strong> Spatial distributions of estimated [Fe/H] vs. [Mg/Fe] across different radial regions in the four galaxies. <br>
    <strong>Right</strong> Estimated gradients of [Fe/H] and [Mg/H] as a function of distance from the galaxy center, beyond the half-light radius.
</div>
{% endcomment %}

<strong>Andromeda galaxy (M31)</strong>

We’ve now taken a similar approach to Andromeda, our giant neighbor about 780 kiloparsecs away. (That’s roughly 2.5 million light-years, if you’re counting.) This time we estimated iron and α-element abundances using g and i photometry from PAndAS and NB515 from HSC. But there’s a twist. At that distance, we don’t have enough spectroscopic training data, the kind that tells the model what’s <em>true</em>. To get around that, we made synthetic photometric data using MIST isochrones and <a href="https://github.com/Roman-UCSD/chemfit" target="_blank">Chemfit</a> (a tool developed by Dr. Gerasimov to extract stellar parameters from PFS spectra), and trained a random forest on it.

With about 76,400 giant star candidates, we found that stars in the halo tend to have less iron and more α-elements as you go farther out. Compared with the Milky Way, M31’s smooth halo looks richer in iron and lower in α, which suggests it may have more relatively young stars from recent mergers. Want the full story of our neighbor? It’s all in <a href="https://arxiv.org/abs/2610.24915" target="_blank">Hong et al. (2026b, submitted)</a> 🌠

{% comment %}
<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/6.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/11.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    You can also have artistically styled 2/3 + 1/3 images, like these.
</div>
{% endcomment %}
