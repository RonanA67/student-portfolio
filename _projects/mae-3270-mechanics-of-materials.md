---
layout: default
title: "MAE 3270 | Beam Torque Wrench Design"
description: "A Cornell mechanics of materials project using MATLAB, Fusion 360, and ANSYS to design a 600 in-lbf beam torque wrench."
wide_content: true
icon: bi-wrench-adjustable
---

<article class="torque-project" markdown="1">

<div class="tw-hero">
  <div>
    <p class="tw-course">Cornell University · MAE 3270 Mechanics of Materials</p>
    <h1>Beam Torque Wrench Design</h1>
    <p>I analyzed a supplied M42 steel baseline with a MATLAB GUI I developed, then used ANSYS to see how the three-dimensional model behaved. I used those results to guide material and geometry iterations, modeled an improved wrench in Autodesk Fusion 360, and evaluated it in ANSYS.</p>
    <p class="tw-scope">This project models the structural portion of a non-ratcheting, 3/8-inch-drive beam wrench. The indicator mechanism is outside the model scope.</p>
  </div>
  {% include torque-wrench-figure.html file="01-ansys-workflow.png" width=547 height=272 eager=true title="ANSYS Workbench workflow" alt="Two Static Structural systems linked through Engineering Data in Workbench." caption="I reused Engineering Data from the baseline system when setting up the improved model." %}
</div>

<dl class="tw-highlights">
  <div><dt>Rated torque</dt><dd>600 <span>in-lbf</span></dd></div>
  <div><dt>Improved FEM deflection</dt><dd>1.3964 <span>in</span></dd></div>
  <div><dt>Analytical criteria met</dt><dd>4 <span>of</span> 4</dd></div>
</dl>

<nav class="tw-contents" aria-label="Project sections">
  <a href="#baseline">Baseline analysis</a>
  <a href="#comparison">Analytical vs. FEM</a>
  <a href="#improved-design">Improved design</a>
  <a href="#reflection">Reflection</a>
</nav>

## Design brief

At **600 in-lbf**, the load point needs to deflect at least **1 in**. The minimum safety factors are **2.0 for strength**, **2.0 for crack growth** from a **0.04 in** crack, and **1.5 for fatigue** over **100,000 cycles** of fully reversed loading at **±600 in-lbf** (*R* = −1). I also considered material cost, weight, machinability, recyclability, and freshwater corrosion resistance.

## Baseline design analysis {#baseline}

### Analytical model

The supplied M42 steel design uses a **16 in** moment arm and a **0.45 in × 0.50 in** rectangular handle. The 0.45 in side is the bending depth *h* and the 0.50 in side is the thickness *b*. I used the assignment inputs of 32 Mpsi for Young’s modulus, 0.29 for Poisson’s ratio, 370 ksi for the reference strength, 15 ksi√in for fracture toughness, 150 ksi for fatigue strength, 0.29 lb/in³ for density, and $6.00/lb for raw material.

I treated the handle as a uniform Euler–Bernoulli cantilever with a lateral point load and an ideal clamp at the drive. The model assumes a constant cross section, a homogeneous and isotropic material, linear elasticity, and small deflections. It resolves nominal bending of the handle. Local stress concentrations, drive compliance, and the full three-dimensional geometry are captured separately by the FEM. I recorded Poisson’s ratio for the 3D model since the beam equations use Young’s modulus alone.

<dl class="tw-equations">
  <div>
    <dt>Loading and rectangular section</dt>
    <dd>
      <math><mi>F</mi><mo>=</mo><mfrac><mi>T</mi><mi>L</mi></mfrac></math>
      <math><mi>A</mi><mo>=</mo><mi>b</mi><mi>h</mi></math>
      <math><mi>I</mi><mo>=</mo><mfrac><mrow><mi>b</mi><msup><mi>h</mi><mn>3</mn></msup></mrow><mn>12</mn></mfrac></math>
      <math><mi>c</mi><mo>=</mo><mfrac><mi>h</mi><mn>2</mn></mfrac></math>
    </dd>
  </div>
  <div>
    <dt>Outer-fiber stress and tip deflection</dt>
    <dd>
      <math><msub><mi>σ</mi><mtext>max</mtext></msub><mo>=</mo><mfrac><mrow><mi>M</mi><mi>c</mi></mrow><mi>I</mi></mfrac></math>
      <math><mi>δ</mi><mo>=</mo><mfrac><mrow><mi>F</mi><msup><mi>L</mi><mn>3</mn></msup></mrow><mrow><mn>3</mn><mi>E</mi><mi>I</mi></mrow></mfrac></math>
    </dd>
  </div>
  <div>
    <dt>Strength, crack growth, and fatigue</dt>
    <dd>
      <math><msub><mi>X</mi><mi>o</mi></msub><mo>=</mo><mfrac><msub><mi>S</mi><mtext>ref</mtext></msub><msub><mi>σ</mi><mtext>max</mtext></msub></mfrac></math>
      <math><msub><mi>K</mi><mi>I</mi></msub><mo>=</mo><mi>Y</mi><msub><mi>σ</mi><mtext>max</mtext></msub><msqrt><mi>π</mi><mi>a</mi></msqrt></math>
      <math><msub><mi>X</mi><mi>K</mi></msub><mo>=</mo><mfrac><msub><mi>K</mi><mtext>IC</mtext></msub><msub><mi>K</mi><mi>I</mi></msub></mfrac></math>
      <math><msub><mi>X</mi><mi>S</mi></msub><mo>=</mo><mfrac><msub><mi>S</mi><mi>f</mi></msub><msub><mi>σ</mi><mi>a</mi></msub></mfrac></math>
    </dd>
  </div>
  <div>
    <dt>Handle weight and raw material cost</dt>
    <dd>
      <math><mi>W</mi><mo>=</mo><mi>ρ</mi><mi>A</mi><mi>L</mi></math>
      <math><mi>C</mi><mo>=</mo><mi>W</mi><mi>p</mi></math>
    </dd>
  </div>
</dl>

Here *T* is the rated torque, *F* is the lateral load, *L* is the moment arm, and *M* = *FL* = *T* is the peak beam moment. *A* is the cross-sectional area, *I* is its second moment of area, *c* is the distance to the outer fiber, and *E* is Young’s modulus. The strength input *S*<sub>ref</sub> is yield strength for a ductile material or ultimate strength for a brittle material.

I used the approximate edge-crack factor *Y* = 1.12 and a crack depth *a* = 0.04 in. Under fully reversed loading, the nominal stress amplitude *σ*<sub>a</sub> equals the maximum nominal bending stress in magnitude. *S*<sub>f</sub> is the fatigue strength at the specified life, *ρ* is density in lb/in³, and *p* is price per pound.

For the baseline, the rectangular section gives *I* = 0.003797 in⁴ and *c* = 0.225 in. Using *M* = 600 in-lbf in the bending equation gives **35,560 psi** maximum nominal normal stress. Using *F* = 600/16 = 37.5 lbf in the deflection equation gives **0.421 in** at the load point. The strength, crack growth, and fatigue safety factors were **10.406**, **1.063**, and **4.219**, respectively. The modeled handle weighed **1.044 lb** and used **$6.26** of material. The baseline met the strength and fatigue thresholds but fell short on deflection and crack growth.

{% include torque-wrench-figure.html file="02-baseline-matlab.png" width=1920 height=1009 title="Baseline MATLAB calculations" alt="MATLAB application showing the baseline inputs, deflected beam, and two failed requirements." caption="The 16 in M42 handle fails the deflection and crack growth checks." %}

### Baseline finite element model

I used the supplied geometry in ANSYS Static Structural with a lateral 37.5 lbf load at the 16 in load point. The 3D model represents the drive restraint over its upper 0.4 in. ANSYS returned **0.4659 in** of total deformation at the load point and a maximum tensile **X-axis normal stress of 50,752 psi** at the drive-to-handle junction. The minimum in that contour was **−53,245 psi** in compression.

{% include torque-wrench-figure.html file="03-baseline-deformation.png" width=1593 height=447 title="Baseline total deformation" alt="ANSYS deformation contour with a maximum marker at the free end." caption="The loaded end reaches 0.4659 in of total deformation." %}

{% include torque-wrench-figure.html file="04-baseline-normal-stress.png" width=1600 height=490 title="Baseline normal stress at the drive" alt="ANSYS X-axis normal stress contour zoomed in on the junction of the square drive and the rectangular handle." caption="The tensile peak of 50,752 psi appears at the drive-to-handle junction." %}

## Analytical and FEM comparison {#comparison}

<table class="tw-table">
  <caption>Baseline results at 600 in-lbf. Percentage increases use the displayed analytical values as the reference.</caption>
  <thead><tr><th scope="col">Metric</th><th scope="col">Analytical</th><th scope="col">FEM</th><th scope="col">Increase</th></tr></thead>
  <tbody>
    <tr><th scope="row">Maximum tensile normal stress</th><td>35,560 psi</td><td>50,752 psi</td><td>+42.7%</td></tr>
    <tr><th scope="row">Load-point deflection</th><td>0.421 in</td><td>0.4659 in</td><td>+10.7%</td></tr>
  </tbody>
</table>

**Stress.** The maximum normal stress calculated by the FEM was 50,752 psi, and by my hand calculations it was 35,560 psi. The FEM likely predicted higher because it could more accurately calculate the stress concentration where the two extrusions meet.

The abrupt change in geometry at the square drive and rectangular handle is a plausible source of stress concentration beyond the nominal beam stress. The comparison uses the reported global X-axis tensile stress. The baseline X-direction deformation reaches 0.46581 in, nearly the full deformation magnitude. That suggests X is close to the loading direction, so I would verify the stress component along the handle axis before interpreting the full 42.7% gap as a longitudinal stress increase.

**Deflection.** The displacement at the end of the wrench calculated by the FEM was 0.4659 inches, and by the hand calculations it was 0.421 inches. The FEM was likely higher because it included the torsion on the section of the drive not clamped. This would allow the end of the wrench to displace slightly more.

The beam model uses an ideal clamp at the handle root. In the 3D model, deformation of the drive below the clamp could also contribute to the larger displacement at the end of the handle.

## Improved design and justification {#improved-design}

### CAD geometry and design iteration

I modeled a **25 in moment arm** and a **0.50 in diameter** solid circular handle. The handle extends 0.625 in behind the drive centerline, and the drive protrudes 0.50 in above the crown of the handle.

{% include torque-wrench-figure.html file="05-improved-cad-drawing.png" width=941 height=402 title="Fusion 360 drawing" alt="Orthographic and isometric views showing the round handle, square drive, and R0.05 drive-corner callout." caption="The drawing calls out the 0.50 in handle diameter, nominal 3/8 in square drive (displayed as 0.38 in), and 0.05 in drive-corner radius. The Fusion STEP model gives a 25 in moment arm, 25.625 in overall length, and 1.00 in overall height." %}

I built the MATLAB GUI to iterate on material properties, moment arm, and cross-section dimensions while checking all four requirements together. The deflected shape and pass/fail indicators updated with the inputs, which let me see how a change that improved one requirement affected the others.

I chose a solid circular handle because it was more practical to grip and removed the rectangular handle’s longitudinal sharp corners. A circle also has the same bending stiffness about every centroidal transverse axis. The round profile gives me a starting point for a smoother transition with a dedicated drive-to-handle fillet. The 0.05 in radius in this model rounds the drive corners, and the FEM still shows a stress concentration at the junction.

<dl class="tw-equations">
  <div>
    <dt>Solid circular section</dt>
    <dd>
      <math><mi>A</mi><mo>=</mo><mfrac><mrow><mi>π</mi><msup><mi>d</mi><mn>2</mn></msup></mrow><mn>4</mn></mfrac></math>
      <math><mi>I</mi><mo>=</mo><mfrac><mrow><mi>π</mi><msup><mi>d</mi><mn>4</mn></msup></mrow><mn>64</mn></mfrac></math>
      <math><mi>c</mi><mo>=</mo><mfrac><mi>d</mi><mn>2</mn></mfrac></math>
    </dd>
  </div>
</dl>

At fixed torque, increasing the moment arm lowers the required force (*F* ∝ 1/*L*) and increases deflection (*δ* ∝ *L*²). With the same cross section, the peak moment still equals the applied torque, so the nominal maximum stress is independent of length. A larger diameter reduces bending stress (∝ 1/*d*³) but reduces deflection faster (∝ 1/*d*⁴) because the second moment of area grows with the fourth power of diameter. Increasing either dimension uses more material and affects weight and handling. Increasing fracture toughness improves the crack growth margin at the same stress and crack depth.

### Material selection

I selected **AISI 4140 low-alloy steel, oil quenched and tempered at 205 °C**. Its stiffness, yield strength, fracture toughness, fatigue strength, and raw material price made it a suitable candidate with the geometry I iterated in MATLAB.

<table class="tw-table">
  <caption>Granta property ranges and the separate values I entered in the MATLAB GUI.</caption>
  <thead><tr><th scope="col">Property</th><th scope="col">Granta data</th><th scope="col">Selected input</th></tr></thead>
  <tbody>
    <tr><th scope="row">Young’s modulus</th><td>30.2–31.3 Mpsi</td><td>31 Mpsi</td></tr>
    <tr><th scope="row">Yield strength</th><td>214–263 ksi</td><td>250 ksi</td></tr>
    <tr><th scope="row">Poisson’s ratio</th><td>0.285–0.295</td><td>0.29</td></tr>
    <tr><th scope="row">Fracture toughness</th><td>21.8–43.7 ksi√in</td><td>40 ksi√in</td></tr>
    <tr><th scope="row">Fatigue strength at 100,000 cycles, <i>R</i> = −1</th><td>Approx. 105–150 ksi from the graph</td><td>125 ksi</td></tr>
    <tr><th scope="row">Density</th><td>0.282–0.285 lb/in³</td><td>0.282 lb/in³</td></tr>
    <tr><th scope="row">Material price</th><td>—</td><td>$0.744/lb</td></tr>
  </tbody>
</table>

On the Granta fatigue curve, I used the value for 10⁵ cycles. At that life and *R* = −1, I selected 125 ksi within the plotted band for the nominal calculation.

The selected fracture toughness of 40 ksi√in is near the upper end of the listed range. The improved beam calculation requires about **38.8 ksi√in** to reach a crack growth safety factor of 2, so passing that check depends on obtaining stock with the assumed toughness.

{% include torque-wrench-figure.html file="07-granta-fatigue-curve.png" width=873 height=502 title="Granta fatigue strength curve" alt="Shaded fatigue strength range versus number of cycles at stress ratio minus one." caption="At 100,000 cycles the graph spans about 105–150 ksi. I used 125 ksi for the beam calculation and about 105 ksi for the conservative FEM-based fatigue estimate." narrow=true %}

### Analytical verification

Using the selected inputs, my improved design meets all four analytical requirements. A **24 lbf** load produces the rated torque and gives a maximum nominal normal stress of **48.89 ksi**. The handle alone weighs **1.384 lb**, with an estimated **$1.03** raw material cost.

<table class="tw-table">
  <caption>Analytical requirements verification at 600 in-lbf. SF means safety factor.</caption>
  <thead><tr><th scope="col">Criterion</th><th scope="col">Minimum</th><th scope="col">M42 baseline</th><th scope="col">4140 design</th></tr></thead>
  <tbody>
    <tr><th scope="row">Load-point deflection</th><td>1.000 in</td><td>0.421 in <span class="tw-fail">Fail</span></td><td>1.314 in <span class="tw-pass">Pass</span></td></tr>
    <tr><th scope="row">Strength SF</th><td>2.0</td><td>10.406 <span class="tw-pass">Pass</span></td><td>5.113 <span class="tw-pass">Pass</span></td></tr>
    <tr><th scope="row">Crack growth SF</th><td>2.0</td><td>1.063 <span class="tw-fail">Fail</span></td><td>2.061 <span class="tw-pass">Pass</span></td></tr>
    <tr><th scope="row">Fatigue SF</th><td>1.5</td><td>4.219 <span class="tw-pass">Pass</span></td><td>2.557 <span class="tw-pass">Pass</span></td></tr>
  </tbody>
</table>

{% include torque-wrench-figure.html file="12-improved-matlab.png" width=1917 height=1020 title="Improved-design MATLAB calculations" alt="MATLAB GUI showing AISI 4140, a 25 in moment arm, a 0.50 in circular handle and four passing criteria." caption="The improved design clears all four nominal checks, with crack growth giving the smallest margin above its threshold." %}

### FEM setup

The boundary condition is that the displacement of the top 0.4 inches of each side of the drive is zero to simulate a bolt.

I exported the Fusion 360 model as a STEP file, prepared the geometry in ANSYS Discovery, and ran a Static Structural analysis in ANSYS Mechanical. I split the four drive faces so I could set all three displacement components to zero over the engaged region. I applied a lateral **24 lbf** force at the end of the handle, giving **600 in-lbf** over the 25 in moment arm.

I set a **0.25 in** global element size and a **0.06 in** local element size at the drive. I used a patch-conforming tetrahedral mesh after MultiZone had difficulty meshing the improved geometry.

{% include torque-wrench-figure.html file="08-improved-boundary-conditions.png" width=1578 height=512 title="Improved FEM loads and constraints" alt="ANSYS model with the restrained zone highlighted at the drive and a red 24 lbf force arrow at the free end." caption="The yellow faces mark the zero-displacement region. The red arrow shows the lateral load at the end of the handle." %}

### FEM results

{% include torque-wrench-figure.html file="09-improved-normal-stress.png" width=1576 height=453 title="Improved wrench normal stress contour" alt="Overall ANSYS X-axis normal stress plot showing a tensile maximum of 59,610 psi." caption="The full-length contour shows the longitudinal normal stress distribution. The tabulated limits are +59,610 and −64,358 psi." %}

{% include torque-wrench-figure.html file="10-improved-stress-concentration.png" width=1571 height=520 title="Stress concentration near the drive" alt="Close-up of the tetrahedral mesh with adjacent tensile and compressive stress regions at the square drive and round handle junction." caption="The close-up shows the local stress concentration where the drive intersects the circular handle." %}

Max stress was at the side perpendicular to the drive and at the corner where the drive meets the rod, at **59,610 psi**.

{% include torque-wrench-figure.html file="11-improved-deformation.png" width=1572 height=517 title="Improved wrench total deformation" alt="Total deformation contour showing the largest displacement at the free end of the round handle." caption="The load point reaches 1.3964 in of total deformation, above the 1 in target." %}

<table class="tw-table">
  <caption>Improved-design results at 600 in-lbf. Stress increases compare magnitudes with the nominal beam stress.</caption>
  <thead><tr><th scope="col">Metric</th><th scope="col">Analytical</th><th scope="col">FEM</th><th scope="col">Increase</th></tr></thead>
  <tbody>
    <tr><th scope="row">Maximum tensile normal stress</th><td>+48.89 ksi</td><td>+59.610 ksi</td><td>+21.9%</td></tr>
    <tr><th scope="row">Minimum compressive normal stress</th><td>−48.89 ksi</td><td>−64.358 ksi</td><td>+31.6%</td></tr>
    <tr><th scope="row">Load-point deflection</th><td>1.314 in</td><td>1.3964 in</td><td>+6.3%</td></tr>
  </tbody>
</table>

The 3D drive-to-handle transition still concentrates stress, even with the round handle. Compliance of the drive and the transition offers a plausible explanation for the additional displacement. At the rated torque, the FEM result corresponds to about **0.00233 in per in-lbf** of structural deflection under the modeled loading. The indicator geometry and calibration would determine the sensitivity of a finished wrench.

For an approximate fatigue check, I took **64.358 ksi**, the largest absolute longitudinal normal stress, as the amplitude under fully reversed linear elastic loading. The lower-bound Granta estimate of **105 ksi** at 100,000 cycles gives **105 / 64.358 ≈ 1.63**, above the required 1.5. This is a single-component estimate. A full multiaxial fatigue assessment would use the local stress history and account for the component’s surface and geometry. The analytical passes apply to the nominal beam calculation. I would investigate the local FEM stresses further before making commercial strength or crack-growth claims.

### Weight, cost, and environmental considerations

The wrench weighs **1.4394 lb**. The cost in USD is at least $0.744/lb × 1.4394 lb = **$1.07**, depending on the total material needed per unit for manufacturing and the price per pound. Granta lists the material as recyclable, corrosion resistant, and having average machinability.

That raw material estimate includes the drive. The analytical handle alone was estimated at **$1.03**. A production estimate would also include stock wasted in machining, heat treatment, labor, finishing, and other manufacturing costs. Granta’s freshwater corrosion rating was acceptable. A commercial design could use a protective finish selected for its intended service environment.

## Reflection {#reflection}

### Manufacturing and selling the wrench

Hypothetically, in order to manufacture and sell this as a product, I would need to consider how the design affects the ease of manufacturing processes, incorporate where the indicator half of the wrench would sit and how it would affect the analysis, and eliminate any sharp edges. I may also consider setting a practical limit on the length of the rod and if using a series of materials would be better in order to reduce weight and distribute weight to the ends. I would also have to consider the geographic source of the materials and any issues with storage or transportation from source to factory, warehouse, then market.

### Knowledge and skills I would need

I would need to know where to accurately research the things I don't know above and have the skills to handle my or other engineers’ time in delegating the various tasks required for this to be made and sold. I would also need to know which people to receive criticism and input from. This would be vital for ensuring that the design is practical and fills a need.

### Learning from people and existing products

I would reach out to industry professionals and professors here at school. I would also try to develop case studies of top competitors’ pipelines of design and manufacturing to see what should be considered and what is most important.

### Lifelong learning

Lifelong learning is essential as an engineer because whatever role an engineer plays in the pipeline of a product being sold relies on knowledge of all the intricacies of the roles before and after them. Having more knowledge allows engineers to create more desirable and practical designs the first time around, accelerating the product pipeline and reducing time until starting their next project. To continuously learn throughout my career, I plan to always be receptive to feedback and absorb the input from all members of any project I take on. My main goal will be to always be gaining experience and strengthening my technical knowledge of other roles.

## Conclusion

I used a reusable MATLAB design tool to apply mechanics of materials and iterate the geometry and material. The baseline fell short on deflection and crack growth. The 25 in AISI 4140 round-handle design met all four analytical requirements, and the Fusion 360 and ANSYS models showed where local stresses and extra compliance matter. Before producing a commercial wrench, I would investigate the transition stresses further, verify stock properties, and develop and validate the indicator mechanism.

<a href="{{ '/projects/' | relative_url }}" class="back-arrow"><i class="bi bi-arrow-left-circle-fill" aria-hidden="true"></i> Back to Projects</a>

</article>
