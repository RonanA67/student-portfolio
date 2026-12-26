---
layout: default
title: "MAE 3270 | Beam Torque Wrench Design"
description: "A Cornell mechanics of materials project using MATLAB, Fusion 360, and ANSYS to design a 600 in-lbf beam torque wrench."
wide_content: true
thumbnail: /assets/images/torque-wrench/05-improved-cad-drawing.png
---

<article class="torque-project" markdown="1">

<p class="tw-course">Cornell University · MAE 3270 Mechanics of Materials</p>

# Beam Torque Wrench Design

I used a series of Ansys apps to design a beam torque wrench that met given requirements. I first analyzed a given base design (without the indicator half) with hand calculations put into a MATLAB GUI I created. I then analyzed the base design in Ansys, to see where the stress concentrations would occur and to look at a more accurate deformation model. I then modeled my own beam torque wrench in Fusion 360 and worked off the setup for the FEA of the base design to quickly analyze my design.

{% include torque-wrench-figure.html file="01-ansys-workflow.png" width=547 height=272 alt="Baseline and improved ANSYS Static Structural systems linked through Engineering Data." %}

I chose a circular handle and iterated through different materials and dimensions in my GUI to arrive at a 25” long rod of AISI 4140. The material and design meet all the given requirements given here:

- Rated torque of 600 in-lbf.
- Load-point deflection of at least 1 in at the rated torque.
- Strength safety factor of at least 2.0.
- Crack growth safety factor of at least 2.0 for a 0.04 in crack.
- Fatigue safety factor of at least 1.5 for 100,000 cycles of fully reversed loading at ±600 in-lbf (<math><mi>R</mi><mo>=</mo><mo>−</mo><mn>1</mn></math>).
- Consideration of material cost, weight, machinability, recyclability, and corrosion resistance.

## Baseline design analysis {#baseline}

### Analytical model

I treated the handle as a uniform Euler–Bernoulli cantilever with a lateral point load and an ideal clamp at the drive. The model assumes a constant cross section, a homogeneous and isotropic material, linear elasticity, and small deflections. It resolves nominal bending of the handle. Local stress concentrations, drive compliance, and the full three-dimensional geometry are captured separately by the FEM. I recorded Poisson’s ratio for the 3D model since the beam equations use Young’s modulus alone.

- Baseline material: M42 steel.
- Moment arm <math><mi>L</mi></math>: 16 in.
- Rectangular handle: 0.45 in bending depth <math><mi>h</mi></math> and 0.50 in thickness <math><mi>b</mi></math>.
- Rated torque <math><mi>T</mi></math>: 600 in-lbf.
- Young’s modulus <math><mi>E</mi></math>: 32 Mpsi.
- Poisson’s ratio <math><mi>ν</mi></math>: 0.29.
- Reference strength <math><msub><mi>S</mi><mtext>ref</mtext></msub></math>: 370 ksi.
- Fracture toughness <math><msub><mi>K</mi><mtext>IC</mtext></msub></math>: 15 ksi√in.
- Fatigue strength <math><msub><mi>S</mi><mi>f</mi></msub></math>: 150 ksi at 100,000 cycles and <math><mi>R</mi><mo>=</mo><mo>−</mo><mn>1</mn></math>.
- Crack depth <math><mi>a</mi></math>: 0.04 in with an approximate edge-crack factor <math><mi>Y</mi></math> of 1.12.
- Density <math><mi>ρ</mi></math>: 0.29 lb/in³.
- Material price <math><mi>p</mi></math>: $6.00/lb.

These are the equations I used:

<div class="tw-calculations">
  <p><math display="block"><mi>F</mi><mo>=</mo><mfrac><mi>T</mi><mi>L</mi></mfrac></math></p>
  <p><math display="block"><mi>M</mi><mo>=</mo><mi>F</mi><mi>L</mi><mo>=</mo><mi>T</mi></math></p>
  <p><math display="block"><mi>A</mi><mo>=</mo><mi>b</mi><mi>h</mi></math></p>
  <p><math display="block"><mi>I</mi><mo>=</mo><mfrac><mrow><mi>b</mi><msup><mi>h</mi><mn>3</mn></msup></mrow><mn>12</mn></mfrac></math></p>
  <p><math display="block"><mi>c</mi><mo>=</mo><mfrac><mi>h</mi><mn>2</mn></mfrac></math></p>
  <p><math display="block"><msub><mi>σ</mi><mtext>max</mtext></msub><mo>=</mo><mfrac><mrow><mi>M</mi><mi>c</mi></mrow><mi>I</mi></mfrac></math></p>
  <p><math display="block"><mi>δ</mi><mo>=</mo><mfrac><mrow><mi>F</mi><msup><mi>L</mi><mn>3</mn></msup></mrow><mrow><mn>3</mn><mi>E</mi><mi>I</mi></mrow></mfrac></math></p>
  <p><math display="block"><msub><mi>X</mi><mi>o</mi></msub><mo>=</mo><mfrac><msub><mi>S</mi><mtext>ref</mtext></msub><msub><mi>σ</mi><mtext>max</mtext></msub></mfrac></math></p>
  <p><math display="block"><msub><mi>K</mi><mi>I</mi></msub><mo>=</mo><mi>Y</mi><msub><mi>σ</mi><mtext>max</mtext></msub><msqrt><mi>π</mi><mi>a</mi></msqrt></math></p>
  <p><math display="block"><msub><mi>X</mi><mi>K</mi></msub><mo>=</mo><mfrac><msub><mi>K</mi><mtext>IC</mtext></msub><msub><mi>K</mi><mi>I</mi></msub></mfrac></math></p>
  <p><math display="block"><msub><mi>σ</mi><mi>a</mi></msub><mo>=</mo><msub><mi>σ</mi><mtext>max</mtext></msub><mtext> (</mtext><mi>R</mi><mo>=</mo><mo>−</mo><mn>1</mn><mtext>)</mtext></math></p>
  <p><math display="block"><msub><mi>X</mi><mi>S</mi></msub><mo>=</mo><mfrac><msub><mi>S</mi><mi>f</mi></msub><msub><mi>σ</mi><mi>a</mi></msub></mfrac></math></p>
  <p><math display="block"><mi>W</mi><mo>=</mo><mi>ρ</mi><mi>A</mi><mi>L</mi></math></p>
  <p><math display="block"><mi>C</mi><mo>=</mo><mi>W</mi><mi>p</mi></math></p>
</div>

### Baseline calculations and results

<div class="tw-calculations">
  <p><math display="block"><mi>F</mi><mo>=</mo><mfrac><mn>600</mn><mn>16</mn></mfrac><mo>=</mo><mn>37.5</mn><mtext> lbf</mtext></math></p>
  <p><math display="block"><mi>M</mi><mo>=</mo><mn>37.5</mn><mo>×</mo><mn>16</mn><mo>=</mo><mn>600</mn><mtext> in-lbf</mtext></math></p>
  <p><math display="block"><mi>A</mi><mo>=</mo><mn>0.50</mn><mo>×</mo><mn>0.45</mn><mo>=</mo><mn>0.225</mn><mtext> in²</mtext></math></p>
  <p><math display="block"><mi>I</mi><mo>=</mo><mfrac><mrow><mn>0.50</mn><mo>×</mo><msup><mn>0.45</mn><mn>3</mn></msup></mrow><mn>12</mn></mfrac><mo>=</mo><mn>0.003796875</mn><mtext> in⁴</mtext></math></p>
  <p><math display="block"><mi>c</mi><mo>=</mo><mfrac><mn>0.45</mn><mn>2</mn></mfrac><mo>=</mo><mn>0.225</mn><mtext> in</mtext></math></p>
  <p><math display="block"><msub><mi>σ</mi><mtext>max</mtext></msub><mo>=</mo><mfrac><mrow><mn>600</mn><mo>×</mo><mn>0.225</mn></mrow><mn>0.003796875</mn></mfrac><mo>≈</mo><mn>35,560</mn><mtext> psi</mtext></math></p>
  <p><math display="block"><mi>δ</mi><mo>=</mo><mfrac><mrow><mn>37.5</mn><mo>×</mo><msup><mn>16</mn><mn>3</mn></msup></mrow><mrow><mn>3</mn><mo>×</mo><mn>32,000,000</mn><mo>×</mo><mn>0.003796875</mn></mrow></mfrac><mo>≈</mo><mn>0.421</mn><mtext> in</mtext></math></p>
  <p><math display="block"><msub><mi>X</mi><mi>o</mi></msub><mo>=</mo><mfrac><mn>370</mn><mn>35.5556</mn></mfrac><mo>≈</mo><mn>10.406</mn></math></p>
  <p><math display="block"><msub><mi>K</mi><mi>I</mi></msub><mo>=</mo><mn>1.12</mn><mo>×</mo><mn>35.5556</mn><msqrt><mi>π</mi><mo>×</mo><mn>0.04</mn></msqrt><mo>≈</mo><mn>14.1166</mn><mtext> ksi√in</mtext></math></p>
  <p><math display="block"><msub><mi>X</mi><mi>K</mi></msub><mo>=</mo><mfrac><mn>15</mn><mn>14.1166</mn></mfrac><mo>≈</mo><mn>1.063</mn></math></p>
  <p><math display="block"><msub><mi>X</mi><mi>S</mi></msub><mo>=</mo><mfrac><mn>150</mn><mn>35.5556</mn></mfrac><mo>≈</mo><mn>4.219</mn></math></p>
  <p><math display="block"><mi>W</mi><mo>=</mo><mn>0.29</mn><mo>×</mo><mn>0.225</mn><mo>×</mo><mn>16</mn><mo>=</mo><mn>1.044</mn><mtext> lb</mtext></math></p>
  <p><math display="block"><mi>C</mi><mo>=</mo><mn>1.044</mn><mo>×</mo><mn>6.00</mn><mo>≈</mo><mtext>$</mtext><mn>6.26</mn></math></p>
</div>

I used these equations in the backend of this GUI, which shows the same results.

{% include torque-wrench-figure.html file="02-baseline-matlab.png" width=1920 height=1009 alt="MATLAB GUI showing the baseline inputs, deflected beam, and two failed requirements." %}

### Baseline finite element model

{% include torque-wrench-figure.html file="03-baseline-deformation.png" width=1593 height=447 alt="Baseline ANSYS total deformation of 0.4659 in at the free end." %}

{% include torque-wrench-figure.html file="04-baseline-normal-stress.png" width=1600 height=490 alt="Baseline ANSYS X-axis normal stress contour showing 50,752 psi near the drive." %}

## Analytical and FEM comparison {#comparison}

The maximum normal stress calculated by the FEM was 50,752 psi, and by my hand calculations it was 35,560 psi. The FEM likely predicted higher because it could more accurately calculate the stress concentration where the two extrusions meet.

The displacement at the end of the wrench calculated by the FEM was 0.4659 inches, and by the hand calculations it was 0.421 inches. The FEM was likely higher because it included the torsion on the section of the drive not clamped. This would allow the end of the wrench to displace slightly more.

## Improved design and justification {#improved-design}

### CAD geometry and design iteration

{% include torque-wrench-figure.html file="05-improved-cad-drawing.png" width=941 height=402 alt="Orthographic and isometric views of the round handle and square drive with dimension callouts." %}

I chose a cylindrical cross section as it reduced sharp corners at the intersection of the drive and rod. This is also more practical to hold. I chose this material because the properties seemed to be in the range of what I needed, granted that the length of the lever arm was variable.

### Material selection

<div class="tw-material-images">
  {% include torque-wrench-figure.html file="06a-granta-material-title.png" width=587 height=37 alt="Low alloy steel, AISI 4140, oil quenched and tempered at 205 °C." %}
  {% include torque-wrench-figure.html file="06b-granta-youngs-modulus.png" width=847 height=26 alt="Young’s modulus 30.2–31.3 Mpsi." %}
  {% include torque-wrench-figure.html file="06c-granta-yield-strength.png" width=836 height=25 alt="Yield strength 214–263 ksi." %}
  {% include torque-wrench-figure.html file="06d-granta-poissons-ratio.png" width=820 height=25 alt="Poisson’s ratio 0.285–0.295." %}
  {% include torque-wrench-figure.html file="06e-granta-fracture-toughness.png" width=842 height=25 alt="Fracture toughness 21.8–43.7 ksi√in." %}
  {% include torque-wrench-figure.html file="06f-granta-density.png" width=872 height=41 alt="Density 0.282–0.285 lb/in³." %}
</div>

{% include torque-wrench-figure.html file="07-granta-fatigue-curve.png" width=873 height=502 alt="Granta fatigue strength in ksi versus cycles at a stress ratio of minus one." %}

I used the value for <math><msup><mn>10</mn><mn>5</mn></msup></math> cycles.

### Analytical verification

{% include torque-wrench-figure.html file="12-improved-matlab.png" width=1917 height=1020 alt="MATLAB GUI showing the improved AISI 4140 design inputs and four passing analytical checks." %}

### FEM setup

{% include torque-wrench-figure.html file="08-improved-boundary-conditions.png" width=1578 height=512 alt="ANSYS setup showing the 24 lbf end load and the restrained drive faces." %}

The boundary condition is that the displacement of the top 0.4 inches of each side of the drive is zero to simulate a bolt.

### FEM results

{% include torque-wrench-figure.html file="09-improved-normal-stress.png" width=1576 height=453 alt="Improved wrench ANSYS X-axis normal stress plot showing a tensile maximum of 59,610 psi." %}

{% include torque-wrench-figure.html file="10-improved-stress-concentration.png" width=1571 height=520 alt="Close-up of the improved wrench stress concentration at the junction of the square drive and round handle." %}

Max stress was at the side perpendicular to the drive and at the corner where the drive meets the rod, at 59,610 psi.

Here is the load-point deflection:

{% include torque-wrench-figure.html file="11-improved-deformation.png" width=1572 height=517 alt="Improved wrench total deformation contour with 1.3964 in at the load point." %}

### Weight, cost, and environmental considerations

The wrench weighs 1.4394 lb. The cost in USD is at least <math><mtext>$0.744/lb</mtext><mo>×</mo><mn>1.4394</mn><mtext> lb</mtext><mo>≈</mo><mtext>$1.07</mtext></math>, depending on the total material needed per unit for manufacturing and the price per pound. Granta lists the material as recyclable, corrosion resistant, and having average machinability.

<section aria-labelledby="reflection" markdown="1">

## Reflection {#reflection}

Hypothetically, in order to manufacture and sell this as a product, I would need to consider how the design affects the ease of manufacturing processes, incorporate where the indicator half of the wrench would sit and how it would affect the analysis, and eliminate any sharp edges. I may also consider setting a practical limit on the length of the rod and if using a series of materials would be better in order to reduce weight and distribute weight to the ends. I would also have to consider the geographic source of the materials and any issues with storage or transportation from source to factory, warehouse, then market.

In terms of the knowledge and skills I would need, I would have to know where to accurately research the things I don't know above and have the skills to handle my or other engineers’ time in delegating the various tasks required for this to be made and sold. I would also need to know which people to receive criticism and input from. This would be vital for ensuring that the design is practical and fills a need.

If my job were on the line, I would look to obtain the knowledge I need by reaching out to industry professionals and professors here at school. I would also try to develop case studies of top competitors’ pipelines of design and manufacturing to see what should be considered and what is most important.

Lifelong learning is essential as an engineer because whatever role an engineer plays in the pipeline of a product being sold relies on knowledge of all the intricacies of the roles before and after them. Having more knowledge allows engineers to create more desirable and practical designs the first time around, accelerating the product pipeline and reducing time until starting their next project. To continuously learn throughout my career, I plan to always be receptive to feedback and absorb the input from all members of any project I take on. My main goal will be to always be gaining experience and strengthening my technical knowledge of other roles.

</section>

<a href="{{ '/projects/' | relative_url }}" class="back-arrow"><span class="bi bi-arrow-left-circle-fill" aria-hidden="true"></span> Back to Projects</a>

</article>
