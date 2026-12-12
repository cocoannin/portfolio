---
layout: project
title: Bridge Truss Design
description: 'Class project for MAE 2020: Statics and Mechanics of Solids'
technologies:
  - Microsoft Excel
featured: true   # change to true to always show this project on your home page
# image: /assets/images/function-graph.png
# imagealt: Bridge truss
---

As part of a class project, I was tasked with developing a suitable truss design for a lightweight pedestrian bridge across a narrow gorge. In proposing a suitable truss configuration, my goal was to select appropriate material, cross-sectional geometry and dimensions of each member; verify that the structure meets the required factor of safety; and minimize the total weight of the structure while satisfying all design requirements.

### Design requirements:
- Bridge span: 12 m
- Truss height: 2.0–3.0 m
- Bridge width: 2.0 m
- Maximum vertical load: 30 kN
- Minimum factor of safety: 2.0
- Maximum allowable vertical deflection: 25 mm
- Support conditions: Pin and roller
- Structural configuration: Planar, pin-jointed truss
  
- Loading conditions:
  - The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load.
  - The loading must be transferred symmetrically to the two longitudinal trusses.
  - Include the self-weight of the truss members in your final design verification.

- Construction requirements:
  - Rigid.
  - Constructed from straight members connected by idealized pin joints.
  - Symmetrical about the centerline of the bridge.
    
<!--
### Design process: 
- [ ] Executive summary and design objectives
- [ ] Initial sketches and proposed truss geometry
- [ ] Dimensioned engineering drawing
- [ ] Free-body diagrams
- [ ] Complete member-force analysis
- [ ] Material and cross-section selection justification with stress analysis
- [ ] Vertical deflection calculation
- [ ] Total structural mass calculation
- [ ] Comparison of design iterations
- [ ] Final design drawing and engineering recommendations
-->

<br />

## My design process:

### Initial considerations in looking at truss design:

- Trusses have pin joints; loads are only applied at joints
- Pedestrian load evenly distributed across the bottom of the bridge; must figure out how that is further distributed amongst the bottom chord joints
- Smaller footbridge allows us to prioritize ease of analysis; having a top chord consisting of multiple diagonal beams at slightly different angles is more useful for bridges that span a longer distance
- Both the pedestrians and self-weight apply a symmetrical load about the centerline of the bridge; take mid-span as the point of maximum deflection


### Multi-step truss analysis:

My plan was to start out by analyzing a base Pratt-style truss with a 4740 mm<sup>2</sup> (68.85 mm × 68.85 mm) rectangular cross section made out of structural steel (ASTM-A36).

![Pratt truss sketch](/assets/images/P_Full.png)

My first step when looking at each truss style was to figure out how the total 30 kN pedestrian load would be distributed amongst the bottom joints. Since the loading is transferred symmetrically to the two longitudinal trusses, each truss would be subjected to a maximum 15 kN load. Furthermore, because the load is uniformly distributed across the span of the bridge, I first calculated the load per distance (kN/m), and then evenly distributed the load to the surrounding joints. The reaction forces at the supports were found through equilibrium equations ($\sum F_x = 0$ and $\sum F_y = 0$).

![Pratt pedestrian load distribution](/assets/images/P_PL.png)

To calculate the internal loads in the truss due to the pedestrian load and its self-weight individually, I utilized the Method of Joints. Using the principle of superposition, I added these two components together to get the total combined load for each member, which allowed me to figure out which members were in tension versus in compression.

![Pratt internal load section diagrams](/assets/images/P_Sections.png)


### Equations and quantities calculated:

To measure strength, I checked the yielding capacity and buckling capacity of each member, as well as the mid-span deflection of the entire bridge. 

In the first two cases; for each member, I found the factors of safety by dividing the maximum possible load by the internal load due to the combined contribution of the pedestrian and self-weight loads, making sure they exceeded the minimum requirement of $\eta = 2$. The equations I used were $\frac{\sigma_y * A}{N_R}}$ and $\frac{P_{cr}}{N_R}}$, with $P_cr$ being the Euler buckling load $P_cr=\frac{\pi^2 EI}{L^2}$ for pin–pin supports.

As I found out, these values can change with cross-section shape, cross-section size, material, and truss style.

I used the virtual work method to calculate the deflection at the middle of the bridge. The aim is to apply a virtual unit load (1 kN) at the exact spot and direction where you want to measure deflection, and compare it to the real system. Reference: [Structures with Prof. H](https://www.youtube.com/watch?v=GbC9bZ9en4Y&t=379s)

![Pratt virtual work](/assets/images/P_Virtual.png)


### Iterations:

From this Pratt truss template, I made different comparisons (only individually changing one variable at a time) between different truss geometries, cross section shapes, cross section areas, and materials. My priority in making decisions was reducing mass, as long as the bridge is able to properly support the load.


## Conclusions on:
### Cross-section shapes:
I compared three different cross section shapes with the same area of 4740 mm^2; rectangular (68.85 mm × 68.85 mm), circular (77.69 mm diameter), and wide flange W150x37.1. I found that while the yield capacity stayed the same, changing the cross sectional area greatly impacted the buckling capacity of the truss; I quantified this by finding the factor of safety of the Euler buckling load (Euler buckling load/internal force present), and saw that the minimum Euler buckling factor of safety of the wide flange shape was approximately 4 times that of the solid square and solid round cross sections for the same dimensions and mass.
Therefore, I concluded that the wide flange cross-section was the best choice in terms of withstanding buckling.


### Materials:
I compared four different materials; Aluminum (6061-T6), structural steel (ASTM-A36), timber (Douglas fir), and concrete (high strength). Each truss had the same cross section and truss structure. I found that the minimum Euler buckling strength was significantly lower for timber and concrete compared to aluminum and steel (triple and double compared to aluminum, respectively). However, I still had to consider the bridge being lightweight; Aluminum weighs about 66% less than steel and deflects only 0.276 mm more, so I decided to continue with aluminum as my material.

Aluminum also leads to a higher yielding factor of safety than steel, even though it has a lower E, because of the effect of its weight.



### Cross-section areas:
Within the wide flange cross section, I wanted to compare different cross sectional areas; I compared 
the higher the ,,, the larger the mass, but the less deflection there is in the bridge. the minimum buckling factor of safety also significantly increases from W150x24 to 29.8; a 184 percent increase. 
When increasing from 29.8 to 37.1, the mass increases by 146 kg (25%), while only decreasing the mid span deflection by 0.1mm and increasing the minimum yielding FoS by 16% and the minimum buckling factor of safety by 20%. Therefore, to prioritize lightness, I decided to continue with the W150x29.8 cross section.


### Truss geometries:
When comparing different geometries, I found that even though the Baltimore style truss added 200kg per side and that the deflection was relatively the same, and the yielding factor of safety decreased by 19.5%, the buckling factor of safety significantly increased by 197%. Adding more members increased the amount of load paths, transferring the load from some of the compression members.

![Howe style truss](/assets/images/H_Full.png)

![Baltimore style truss](/assets/images/B_Full.png)

![Baltimore pedestrian load distribution](/assets/images/B_PL.png)

![Swapped Baltimore style truss](/assets/images/B_Swap_Full.png)

Adjustments to the baltimore truss
By replacing members BH and DI with CH and CI, the buckling capacity improved by 12.3% while the mid span deflection only increased by 4.3%, with the downward deflection of 0.855 mm still being well under the maximum of 25mm. The truss stays statically determinate.


