---
layout: project
title: MAE 4272 Wind Turbine Blade Design
description: With a team, designed, 3D printed and wind-tunnel tested a small wind turbine blade, using blade element momentum theory to set the twist and chord and comparing the predicted performance with measured power.
technologies: [Ansys Fluent, Python, LabVIEW, Blade Element Momentum Theory, 3D Printing]
image: {{ "/assets/images/Blade-Ansys-CFD.png" | relative_url }}
imagealt: Ansys Fluent pressure and velocity results for a wind turbine blade
---

**Project overview.** In MAE 4272 (Fluids and Heat Transfer Laboratory), my team was asked to design a small wind turbine blade that would perform well in a realistic wind climate and survive being tested in a wind tunnel. The constraints were a maximum blade length of 6 in, compatibility with a standard 1 in hub, a fixed operating speed below 2000 RPM, and wind speeds following a Weibull distribution (most probable speed about 4.8 m/s). The blade also had to stay below the strength limits of the 3D-printing material and keep its torque within the range of the magnetic particle brake used to load the turbine.

**Design process.** We used the full 6 in length and chose a design speed of 1500 RPM, a tip-speed ratio of about 5.8 at the most probable wind speed. We selected the SG6043 airfoil for its high lift-to-drag ratio at low Reynolds number, and set the twist so that every blade section operates at the same angle of attack (8°). We then used blade element and momentum theory to find the chord at each radius, which gives the wide root and narrow tip shown below. A blade-element simulation, solved with Newton's method for the unloaded speed, predicted the torque, the bending and tensile stresses, and the power across the range of wind speeds. It showed the stresses well below the material limits and set the range of wind speeds that were safe to test.

![Chord and pitch distributions]({{ "/assets/images/Blade-Chord-Pitch-Distribution.png" | relative_url }})

*Chord and pitch distributions along the blade, derived from blade element and momentum theory.*

**Testing summary.** We mounted the 3D-printed blade in a wind tunnel and measured the free-stream speed with a Pitot-static tube. A magnetic particle brake applied a known torque, and a LabVIEW program recorded rotation speed and torque, so the shaft power could be calculated as P = τΩ. We swept the brake load at four wind speeds (4.0, 4.6, 5.0 and 5.5 m/s) and analyzed power, power coefficient, and tip-speed ratio against rotation speed. The blade survived all tests. The measured power was about an order of magnitude below the idealized prediction (a peak of about 0.65 W at 5.5 m/s against about 6.4 W predicted), while the unloaded rotation speed was predicted to within roughly 10%. That pattern suggests that the geometry and twist were right but the idealized lift and drag data overestimated the force, most likely because of the low Reynolds number, 3D-printed surface and geometry, and bearing and brake friction. For a second iteration we would model the induction along the span and use airfoil data at the true Reynolds number, enlarge the chord near the tip, and refine the brake steps near stall to capture the power peak.

![Predicted and measured power]({{ "/assets/images/Blade-Power-Predicted-vs-Measured.png" | relative_url }})

*Predicted (solid) and measured (dashed) power against rotation speed and tip-speed ratio for the four wind speeds tested.*

**My contribution.** I contributed to the design, testing and analysis of our team's blade. To build intuition for how a blade loads in flow, I also ran a computational fluid dynamics (CFD) study in Ansys Fluent on a course-provided preliminary blade, a single blade in a rotating frame at 5 m/s and 1600 RPM. The results (below) show a strong low-pressure region just behind the leading edge on the outer part of the blade, with the pressure difference between the two faces concentrated toward the tip, which is where most of the torque is produced.

![Ansys Fluent results for the preliminary blade]({{ "/assets/images/Blade-Ansys-CFD.png" | relative_url }})

*Ansys Fluent results for the course's preliminary blade (not our final design): surface pressure on the blade (left, from about -970 Pa to +490 Pa) and relative velocity around a section near the tip (right).*
