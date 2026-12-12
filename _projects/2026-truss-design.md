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

As part of a class project, I was tasked with developing a suitable truss design for a lightweight pedestrian bridge across a narrow gorge. In proposing a suitable truss configuration, my goal was to select appropriate material, cross-sectional geometry and dimensions of each
member; verify that the structure meets the required factor of safety; and minimize the total weight of the structure while satisfying all design requirements.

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

<br />

## My design process:

### Initial considerations in looking at truss design:

My initial considerations were that trusses only have pin joints, and loads are only applied at joints. The pedestrian load should be evenly distributed across the bottom of the bridge, and I need to calculate how much load is on each joint (not completely evenly distributed across the joints).

Smaller bridge; prioritizing ease of analysis; Keeping amt of different angles as minimal as possible, not a ton of slightly differently angled diagonal beams; that’s more useful for longer spans


### Multi-step truss analysis:

To have a template to work from, I started out by analyzing a simple Pratt truss made with beams of square cross section 50 mm x 50 mm and structural ASTM A36 steel.

After drawing out the truss structure and appropriately distributing the pedestrian load across the bottom joints, I used the Method of Joints to figure out the relations between the internal loads in different beams, and also figured out which members are in compression versus in tension. I utilized superposition to figure out the combined effect of the pedestrian load and the self load of the beams on the bridge structure, which I then used to find the yielding capacity and max buckling load of each of the members.


### Equations and quantities calculated:

From the yielding capacity (should be greater than or equal to the factor of safety) and max buckling load of compressive members; by dividing max buckling load by the factor of safety, I compared those values for each member to the actual total load to determine if the chosen cross section and area was of the beams was adequate.

Using the calculated bar weights to find the total weight of the bridge (applied at the joints), I was able to find the reactions at the pin and roller supports. 

Moving on, I used the virtual work method to calculate the deflection at the middle of the bridge. I chose the mid-span as the point of maximum deflection because both the pedestrian load and self weight apply a symmetrical load across the span.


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

Adjustments to the baltimore truss
By replacing members BH and DI with CH and CI, the buckling capacity improved by 12.3% while the mid span deflection only increased by 4.3%, with the downward deflection of 0.855 mm still being well under the maximum of 25mm. The truss stays statically determinate.


