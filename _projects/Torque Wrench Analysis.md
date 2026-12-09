---
layout: project
title: Torque Wrench Analysis
description: Homework Assignment
image: /assets/images/real_torque_wrench.jpg
---

<div class="info-box" style="border-left-color: #0077cc; background:#f2f7ff;">
  <h3 style="color: black;">Project Outline</h3>
  <p style="color: black;">In Mechanics of Materials class, we were tasked with designing a theoretical torque wrench under specific requirements.</p>
</div>

## Overview
Our assignment was to design a non-ratcheting, 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf--an indicator bar of the torque wrench measures the displacement.

The design goal was to maximize the wrench handle deflection relative to the torque wrench head at the rated torque and was required to have a deflection of at least one inch at the rated torque of 600 in-lbf.
Higher displacement output will lead to more sensitivity and improve the usability of the wrench andthe constraints are that the wrench must not fail due to static loading, crack growth, or fatigue.
Specifically:
attain at least a deflection of 1 inch at the rated torque of 600 in-lbf.
- safety factor of 2 for yield or brittle failure
- safety factor of 2 for crack growth from an assumed crack of depth 0.04 inches (1 mm).
- fatigue stress safety factor of X = 1.5.
- any material may be used
- low cost and good machinability
- the lighter the design, the easier to handle
- recyclable and corrosion resistant


## Drawings and Analysis
Below are my initial design considerations and calculations
<div style="width: 100%; height: 700px;">
    <iframe
        src="{{ '/assets/3270finalhw/initialAnalysis.pdf' | relative_url }}"
        width="100%"
        height="100%"
        style="border: none;">
    </iframe>
</div>

## Iterative Design
I ended up choosing TPC (Shore D55), a medium-hard thermoplastic copolyester elastomer with a lower Young's modulus than metals and relative good strength.
After selecting a material, below is the use of my MATLAB script to analytically determine the various mechanical specifications and material properties.
<div style="width: 100%; height: 700px;">
    <iframe
        src="{{ '/assets/3270finalhw/iterationDesign.pdf' | relative_url }}"
        width="100%"
        height="100%"
        style="border: none;">
    </iframe>
</div>

## Fusion CAD and ANSYS FEM analysis
Fusion CAD model of torque wrench:
![Torque Wrench CAD]({{ "/assets/3270finalhw/tw_cad.jpeg" | relative_url }}){: style="width:100%; display:block;" }

ANSYS Results:
![Displacement]({{ "/assets/3270finalhw/def.jpg" | relative_url }}){: style="width:100%; display:block;" }
![Stress]({{ "/assets/3270finalhw/stress.jpg" | relative_url }}){: style="width:100%; display:block;" }

## Analysis and Conclusions
- MATLAB produced a load point deflection of 3.667 inches and a max normal stress of 1.07 ksi.
- ANSYS produced a load deflection of 11.358 inches and a max normal stress of 118.34 ksi.
- These values do not appear relatively close to each other--the ANSYS model appears to have a high stress and deformation at the joining of the drive and wrench body, something that the simple static MATLAB analysis does not incorporate.

## Reflection
As far as external factors, I would consider manufacturability specifically in terms of how the driver and body will be joined (i.e. welding or molding).
I would also consider how the weight would change to make the wrench realistic to use, such as a thicker handle, added rubber grip, rounded edges, etc.
Perhaps safety could also be considered: will the material abruptly fracture if stress is too high, or is there a gradual bending and failure?
My experience thus far with polymers is 3D printing, so another type of required manufacturing like molding may require more skills. But in terms of metal, I could carve our a wrench (again, manufacturing interms of welding is something I have not done).
If I wanted to learn more skills, my first option (beyond the internet) would just be to ask professional engineers or my professors for help. Being willing to ask people for help is a trait I have learned to be very valuable.
Lifelong learning is essential because the field of engineering (and technology) is always advancing and evolving, requiring adaptation to be able to continue to contribute.
In terms of my career, I see myself approaching continuous learning with an curious and open mind--being willing to explore and learning new things.
