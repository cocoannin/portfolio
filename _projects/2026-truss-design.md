---
layout: project
title: Bridge Truss Design
description: 'Class project for MAE 2020: Statics and Mechanics of Solids'
technologies:
  - Microsoft Excel
featured: true   # change to true to always show this project on your home page
image: /assets/images/Jakob-Rope-Systems-Cornell-Bridge.png
imagealt: 'Bridge at Cornell University. Credit: Jakob Rope Systems'
imagecredit: 'Jakob Rope Systems'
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

![Pratt truss sketch]({{ '/assets/images/P_Full.png' | relative_url }})

My first step when looking at each truss style was to figure out how the total 30 kN pedestrian load would be distributed amongst the bottom joints. Since the loading is transferred symmetrically to the two longitudinal trusses, each truss would be subjected to a maximum 15 kN load. Furthermore, because the load is uniformly distributed across the span of the bridge, I first calculated the load per distance (kN/m), and then evenly distributed the load to the surrounding joints. The reaction forces at the supports were found through equilibrium equations ($\sum F_x = 0$ and $\sum F_y = 0$).

![Pratt pedestrian load distribution]({{ '/assets/images/P_PL.png' | relative_url }})

To calculate the internal loads in the truss due to the pedestrian load and its self-weight individually, I utilized the Method of Joints. Using the principle of superposition, I added these two components together to get the total combined load for each member, which allowed me to figure out which members were in tension versus in compression.

![Pratt internal load section diagrams]({{ '/assets/images/P_Sections.png' | relative_url }})

For the material properties, I referenced Appendices C and D from Statics and Mechanics of Materials by Ferdinand P. Beer, E. Russell Johnston Jr., John T. DeWolf, and David F. Mazurek.


### Equations and quantities calculated:

To measure strength, I checked the yielding capacity and buckling capacity of each member, as well as the mid-span deflection of the entire bridge. 

In the first two cases; for each member, I found the factors of safety by dividing the maximum possible load by the internal load due to the combined contribution of the pedestrian and self-weight loads, making sure they exceeded the minimum requirement of $\eta = 2$. The equations I used were $\frac{\sigma_y * A}{|N_R|}$ and $\frac{P_{cr}}{|N_R|}$, with $P_cr$ being the Euler buckling load $P_cr=\frac{\pi^2 EI}{L^2}$ for pin–pin supports.

As I found out, these values can change with cross-section shape, cross-section size, material, and truss style.

I used the virtual work method to calculate the deflection at the middle of the bridge. The aim is to apply a virtual unit load (1 kN) at the exact spot and direction where you want to measure deflection, and compare it to the real system. Reference: [Structures with Prof. H](https://www.youtube.com/watch?v=GbC9bZ9en4Y&t=379s)

![Pratt virtual work]({{ '/assets/images/P_Virtual.png' | relative_url }})


### Iterations:

From this truss template, I began to make comparisons between truss styles, cross-section shapes, cross-sectional areas, and materials by changing one variable at a time. To repeat these calculations efficiently, I utilized Microsoft Excel to create different sheets for comparison.

Overall, my main priority in making certain choices was to reduce mass, given that the bridge was able to properly support the load. 


## Conclusions:
### Cross-section shapes:

Keeping truss style and material the same, I compared three different cross-section shapes with the same area of 4740 mm<sup>2</sup>. 

|    | Rectangular | Circular | Wide Flange |
| ------------- | ------------- | ------------- | ------------- |
| Dimensions  | 68.85 mm × 68.85 mm | 77.69 mm diameter | W150x37.1 |
| Minimum yielding FoS | 62.75 | 62.75 | 62.75 |
| Minimum Euler buckling FoS | 15.19 | 14.50 | 57.75 |

While the yield capacity stayed the same for all three cases, changing the shape of the cross-sectional area greatly impacted the buckling capacity of the truss. The minimum Euler buckling FoS of the wide flange shape is 3.80 times that of the rectangular and 3.98 times the circular, for the same area and mass.
From this, I concluded that the wide flange cross-section was the best choice.


### Materials:

Using a Pratt-style truss with a W150x37.1 cross-section as my base, I compared four different materials. 

|    | Structural steel (ASTM-A36) | Aluminum (6061-T6) | Concrete (high strength) | Timber (Douglas fir) |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| E (GPa) | 200 | 70 | 30 | 13 |
| Mass per side (kg) | 2,109.95 | 727.48 | 622.79 | 126.17 |
| Midspan deflection (mm) | 0.371 | 0.647 | 1.437 | 2.519 |
| Min. yielding FoS | 62.75 | 99.57 | -- | -- |
| Min. Euler buckling FoS | 57.75 | 33.26 | 14.99 | 8.59 |

Based on the calculated values for buckling capacity, I decided to immediately eliminate timber and concrete in favor of aluminum. Aluminum’s buckling FoS was 3.87 times Douglas fir’s and 2.22 times concrete’s.

When comparing aluminum and steel, I found that aluminum weighs 65.5% less than steel while deflecting only 0.276 mm more. The yielding FoS of aluminum is also greater by 58.68%; even though it has a lower modulus of elasticity, its low density and self-weight leads to lower internal member forces.

I concluded that 6061-T6 Aluminum would be the best choice of material.


### Cross-sectional areas:

Within the wide flange cross section, I wanted to compare different cross sectional areas.

| Section | Area (mm²) | Mass per side (kg) | Midspan deflection (mm) | Min. yielding FoS | Min. Euler buckling FoS |
|---|---:|---:|---:|---:|---:|
| W150×18 | 2,290 | 351.46 | 1.107 | 58.49 | 7.03 |
| W200×19.3 | 2,480 | 380.62 | 1.039 | 62.30 | 6.36 |
| W150×24 | 3,060 | 469.64 | 0.883 | 73.19 | 9.77 |
| W150×29.8 | 3,790 | 581.68 | 0.755 | 85.50 | 27.77 |
| W150×37.1 | 4,740 | 727.48 | 0.647 | 99.57 | 33.26 |

The higher the nominal mass per unit length (kg/m), the less deflection there is in the bridge. The minimum buckling FoS also significantly increases by 184% when going from W150x24 to W150x29.8. 

When increasing from W150x29.8 to W150x37.1, the mass increases by 145.80 kg (25.1%) while only decreasing the mid span deflection by 0.108 mm. The minimum yielding FoS increases by 16.5%, while the minimum buckling FoS increases by 19.8%. Therefore, to prioritize the lightness of the bridge, I decided to continue with the W150x29.8 cross section.


### Truss geometries:

When comparing different truss styles, I found that even though the Baltimore truss added 200 kg per side, the yielding FoS decreased by 16.4%, and the deflection was relatively the same compared to the simpler Pratt and Howe trusses, the buckling FoS significantly increased by 197%. Adding more members increased the amount of load paths, transferring the load from some of the compression members.

| Truss style | Members per side | Mass per side (kg) | Midspan deflection (mm) | Min. yielding FoS | Min. Euler buckling FoS |
|---|---:|---:|---:|---:|---:|
| Pratt | 21 | 581.68 | 0.755 | 85.50 | 27.77 |
| Howe | 21 | 581.68 | 0.818 | 85.50 | 27.77 |
| Baltimore | 45 | 785.21 | 0.819 | 71.50 | 82.44 |

Howe-style truss:
![Howe style truss]({{ '/assets/images/H_Full.png' | relative_url }})

Baltimore-style truss:
![Baltimore style truss]({{ '/assets/images/B_Full.png' | relative_url }})

Pedestrian load distribution for the Baltimore truss:
![Baltimore pedestrian load distribution]({{ '/assets/images/B_PL.png' | relative_url }})

#### Adjustments to the Baltimore Truss:
By replacing members BH and DI with CH and CI, the buckling capacity improved by 12.3% while the mid span deflection only increased by 4.3%, with the downward deflection of 0.855 mm still being well under the maximum of 25 mm. With this configuration, the truss also stays statically determinate.

| Configuration | Members per side | Mass per side (kg) | Midspan deflection (mm) | Min. yielding FoS | Min. Euler buckling FoS |
|---|---:|---:|---:|---:|---:|
| Original with BH and DI | 45 | 785.21 | 0.819 | 71.50 | 82.44 |
| CH and CI replace BH and DI | 45 | 785.21 | 0.855 | 71.50 | 92.57 |

![Swapped Baltimore style truss]({{ '/assets/images/B_Swap_Full.png' | relative_url }})

I chose this truss style to be my final design, with a W150x29.8 cross-section and 6061-T6 Aluminum material.

