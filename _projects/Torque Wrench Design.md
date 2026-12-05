---
layout: project
title: Torque Wrench Design
description: Designed a torque wrench to withstand static loading, cracks, and fatigue.
technologies: 
image: /assets/images/torquewrench.png
authors: James Kurtis, Gavin Sneyd
downloads:
  - title: Full report (PDF)
    path: /assets/files/MaterialsProject.pdf
---
## The Baseline Design

### Results

#### Results from hand calculation of base design showing maximum normal stress (anywhere) and deflection of the load point.

![Hand calculations for the baseline torque wrench]({{ '/assets/images/torque-wrench/baseline-hand-calcs.jpg' | relative_url }}){: .narrow}

#### Results from FEM calculation of base design. From the FEM find the maximum normal stress (anywhere) and deflection of the load point.

Maximum normal stress: -50191Psi

![FEM normal stress in the baseline torque wrench]({{ '/assets/images/torque-wrench/baseline-fem-stress.jpg' | relative_url }})

Deflection of the load point: 0.467in

![FEM deformation of the baseline torque wrench]({{ '/assets/images/torque-wrench/baseline-fem-deflection.jpg' | relative_url }})

### Questions

#### How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?

The FEM maximum normal stress is 49.968 ksi while the hand calculated value is 35.56 ksi. This is a significant difference of 28.83% error. Looking at the FEM model, it shows the maximum normal stress occurring not in the handle, but in the drive instead. The maximum stress in the handle occurs at the same lengthwise location where the drive is located, but in the hand calculations, normal stress in the drive isn’t accounted for. The FEM is able to better show the local variations in stress at joints and other such points of interest on the design.

#### How do the FEM and hand calculated displacements compare? If they differ, why?

The FEM maximum displacement is 0.46686 in and the hand calculated value is 0.421 in. This is a closer comparison, with a 9.82% error. The difference is quite small, but could be caused by more accurate modeling by the FEM of internal loading conditions, or alternatively a buildup of slight inaccuracies in the mesh as the analysis moves from the fixed end towards the end of maximum deflection. The correct value of deflection could be better represented by either the hand calculation or the model, and would need to be exactly determined experimentally.

## Your Design

The improved design has a longer handle, which allows for more deflection in the free end. This was a failure of the baseline design, and so we decided to decrease the stiffness of our design, changing the length and material (Young's modulus E) in order to meet the criteria of 1 in. We decided to keep the same general shape of a rectangular cross section from the baseline design, since that geometry is already rather resistant to purely beam bending loading. The most resistant and weight efficient shape would look more like an I beam, but we had to balance the desire for resistance to fracture from bending with the desire for deflection.

The baseline design failed the fracture criteria as well, so we chose a material with improved fracture toughness of 76.4ksi√in instead of the baseline 15ksi√in. This allowed us to ensure that we meet the fracture requirements and then work backwards changing the cross section dimensions incrementally (using a MATLAB code) to decrease X<sub>k</sub> and allow for more bending and deflection until both previously failed criteria were fulfilled, and the other criteria weren’t compromised. After iterating multiple times, we settled on a rectangular geometry with a width of 0.44in and a thickness of 0.6in.

### Results

#### Image(s) of CAD model. Must show all key dimensions.

![CAD model of the improved torque wrench]({{ '/assets/images/torque-wrench/cad-side.jpg' | relative_url }})

![CAD model with the overall length dimensioned]({{ '/assets/images/torque-wrench/cad-length.jpg' | relative_url }})

<div class="gallery" style="--cols: minmax(0, 1.56fr) minmax(0, 1.52fr)">
  <img src="{{ '/assets/images/torque-wrench/cad-end.jpg' | relative_url }}" alt="CAD close-up of the end of the handle" loading="lazy">
  <img src="{{ '/assets/images/torque-wrench/cad-drive.jpg' | relative_url }}" alt="CAD close-up of the square drive" loading="lazy">
</div>

<div class="gallery" style="--cols: minmax(0, 2.12fr) minmax(0, 0.99fr)">
  <img src="{{ '/assets/images/torque-wrench/cad-width.jpg' | relative_url }}" alt="CAD model with the handle thickness dimensioned" loading="lazy">
  <img src="{{ '/assets/images/torque-wrench/cad-thickness.jpg' | relative_url }}" alt="CAD model with the handle width dimensioned" loading="lazy">
</div>

#### Describe material used and its relevant mechanical properties.

The material selected for the new torque wrench design is a Titanium alpha-beta alloy: Ti-6Al-4V (Annealed). It is a ductile metal with an elastic modulus of 16Mpsi and Poisson’s ratio of 0.31. The titanium alpha-beta alloy has a yield strength of 114ksi and a fracture toughness of 76.4ksi√in. It has a fatigue strength of 47.4ksi after 10<sup>7</sup> cycles.

#### Diagram communicating how loads and boundary conditions were applied to your FEM model.

![FEM setup showing the force applied at the end of the handle]({{ '/assets/images/torque-wrench/fem-load.jpg' | relative_url }})

![FEM setup showing the fixed displacement on the square drive]({{ '/assets/images/torque-wrench/fem-fixed-drive.jpg' | relative_url }}){: .narrow}

![Sketch of the loads: force at the handle end, zero displacement at the drive]({{ '/assets/images/torque-wrench/loads-sketch.jpg' | relative_url }})

#### Contour plot of maximum normal stress from FEM

![FEM contour plot of normal stress in the improved design]({{ '/assets/images/torque-wrench/fem-stress.jpg' | relative_url }})

#### Summarize results from FEM calculation showing maximum normal stress (anywhere) and load point deflection

The maximum normal stress in the structure under this loading is 55824psi, which is well under the titanium alpha-beta alloy’s yield strength of 114000psi. This means that the design very safely passes the criteria for static loading. Overall, the stress in the torque wrench averages quite low throughout the body at around 7000psi, with the maximum normal stresses appearing in stress concentrations between the boundary of the fixed faces of the drive and the rest of the body.

![Close-up of the stress concentration where the drive meets the handle]({{ '/assets/images/torque-wrench/fem-stress-detail.jpg' | relative_url }})

The load point sees a deflection of 1.159in, which is above the required deflection of 1in by about 16%.

![FEM deformation of the improved design]({{ '/assets/images/torque-wrench/fem-deflection.jpg' | relative_url }})

![FEM deformation of the improved design, side view]({{ '/assets/images/torque-wrench/fem-deflection-side.jpg' | relative_url }})

#### Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion resistance of your design.

Titanium alpha-beta alloy has a density of 0.159 lb/in<sup>3</sup>. With a total volume of just about 7.74in<sup>3</sup>, the entire wrench has a mass of 1.231lb, which is quite light and easy to handle, only weight ⅕ of a pound greater than the base geometry at 1.044lb. The titanium alloy has a cost of 10.8 dollars per pound according to Granta, meaning that this design costs $13.29 dollars. As stated in the hand calculations, we were aware that we would most likely require a more costly material, since we required more robust, strong material properties. The jump in cost from $6.26 to $13.29 was acceptable, since after accounting for shipping and other costs, we estimated that the final cost of production would fall under the market price range of $75-$500 for this type of tool.

Titanium alloys are generally considered difficult to machine, and this one in particular has a machining speed of 38.2sfm. We justified this with our extremely simple geometry, with a majority of the machining being slight fillets to the stock. This is another reason selecting a rectangular cross section gave us more flexibility in our design and material selection.

Grade 5 Titanium alloys like this alpha-beta alloy are the most commonly used alloys of titanium in industry, and the material is recyclable. It also has incredibly high resistance to corrosion from water, acids, and alkalis, meaning it has exceptional corrosion resistance.

## Reflection

This design would clearly be just a first step. A lot of other factors would come into the process and a lot to know. Address the questions below with a few lines for each question.

#### What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

One of the most significant considerations that could be made for the manufacture of a tool like this is practicality. The current design is 18.5 inches long, which is a rather long and bulky object for a consumer to both store and use, despite the design's very thin cross section. Another constraint on the design that we might consider would be to limit the length of the tool so that it can be handled easily. A very important factor in designing is also to ensure that there are no sharp edges on the tool when it is sold to the public. Machined metals can be razor sharp and easily cut into somebody’s hands if they are holding a non-rounded edge.

#### What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

We think the most important information to know in order to fully design a torque wrench is the specifics of machining. What machining techniques are the cheapest or quickest to use for mass production? Is it better to cast the entire design into a mold or to shape it from existing stock, and how does that affect the properties of the finished product? We think that there is a lot of knowledge that we don’t have about designing a product to sell versus designing one to be mechanically strong. We also wonder if there is more materials science knowledge on torsional failure or other failure modes that could be considered in the design of the tool.

#### Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

This information would likely be best acquired through conversation with people who already have experience in designing tools or other mass-produced devices like this. Reaching out to engineers who work on designing such tools would likely be the best source of information for designing and manufacturing the torque wrench because they have much more experience, and perhaps mastery. They could be familiar with fringe cases, tips and tricks, and other rare or more realistic occurrences that wouldn’t be taught in a classroom.

#### As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

Lifelong learning is essential for engineers because there is almost always room for improvement in any design. As humanity develops its knowledge and understanding of the physical world, a good engineer has to keep up with that development if they are to succeed in the competitive realm that is engineering for a profession. Engineering can sometimes have a right or wrong answer, and if another engineer has the knowledge to design a product that is superior to yours, then your design may become obsolete. Because of this, it is essential that engineers learn continuously how to design better, cheaper, and more efficiently. I envision myself continuing my learning in engineering by keeping myself engaged with interesting subjects. I would read books on interesting subjects like composite laminate theory, or vehicle dynamics, as well as watching youtube videos on interesting engineering topics in my free time, which is something I already do.

## Appendix

### MATLAB CODE to iterate for improved design

{% raw %}
```matlab
% MAE 3270 Fall 2026 Last HW
clear; clc;

spec.M         = 600;    % max torque (in-lbf)
spec.a         = 0.04;   % assumed crack depth (in)
spec.F         = 1.12;   % edge-crack geometry factor
spec.drive     = 0.375;  % side length of square drive (in)
spec.req_delta = 1.0;    % required load point deflection (in)
spec.req_Xo    = 2.0;    % required strength safety factor
spec.req_XK    = 2.0;    % required crack growth safety factor
spec.req_XS    = 1.5;    % required fatigue safety factor

% Material: Ti-6Al-4V, annealed
mat.name = 'Ti-6Al-4V, annealed';
mat.E = 16e6;               % Young's modulus (psi)
mat.nu = 0.31;              % Poisson's ratio
mat.su = 114e3;             % yield strength (psi)
mat.ductile = true;
mat.KIC = 76.4e3;           % fracture toughness (psi*sqrt(in))
mat.sfatigue = 47.4e3;      % fatigue strength (psi)
mat.rho = 0.159;            % density (lb/in^3)
mat.cost = 10.8;            % dollars per lb
mat.recyclable = 'yes';
mat.fresh_water_resistance = 'excellent';
mat.machinability = 'poor';

% Design inputs
L             = 18.5;   % in
h             = 0.30;   % in
b             = [];     % in
stress_margin = 1.1;
b_step        = 0.005;

% Improved design
[b_exact, s_allow, governs, s_design] = size_thickness(mat, h, stress_margin, spec);
if isempty(b)
    b = ceil(b_exact/b_step - 1e-9)*b_step;
    heading = sprintf('IMPROVED DESIGN (b sized to %.4f in, rounded up to %.3f in)', b_exact, b);
else
    heading = sprintf('IMPROVED DESIGN (b = %.3f in as entered; thickness for a %.2f margin = %.4f in)', ...
        b, stress_margin, b_exact);
end
des = analyze_handle(mat, L, h, b, spec);
print_report(heading, mat, des, spec);
fprintf('\nsizing: allowable stress %.1f ksi (%s governs), design stress = allowable/%.2f = %.1f ksi\n', ...
    s_allow/1e3, governs, stress_margin, s_design/1e3);
fprintf('actual margin on the allowable stress = %.2f\n', s_allow/des.sigma);

function [s_allow, governs] = allowable_stress(mat, spec)
% Largest stress that meets all three safety factors
    limits = [mat.su/spec.req_Xo, ...
              mat.KIC/(spec.req_XK*spec.F*sqrt(pi*spec.a)), ...
              mat.sfatigue/spec.req_XS];
    names = {'strength', 'fracture', 'fatigue'};
    [s_allow, idx] = min(limits);
    governs = names{idx};
end

function [b, s_allow, governs, s_design] = size_thickness(mat, h, stress_margin, spec)
% Thickness
    [s_allow, governs] = allowable_stress(mat, spec);
    s_design = s_allow/stress_margin;
    b = 6*spec.M/(s_design*h^2);
end

function res = analyze_handle(mat, L, h, b, spec)
% Hand calcs
    P = spec.M/L;
    I = b*h^3/12;
    res.L = L;
    res.h = h;
    res.b = b;
    res.sigma = 6*spec.M/(b*h^2);
    res.tau_max = 1.5*P/(b*h);
    res.delta = P*L^3/(3*mat.E*I);
    res.Xo = mat.su/res.sigma;
    res.XK = mat.KIC/(spec.F*res.sigma*sqrt(pi*spec.a));
    res.XS = mat.sfatigue/res.sigma;
    res.weight = mat.rho*b*h*L;
    res.cost = res.weight*mat.cost;
    res.sensitivity = res.delta/spec.M;
end

function print_check(text, ok)
    if ok
        fprintf('%s\n', text);
    else
        fprintf('%s  (fails this criterion)\n', text);
    end
end

function print_report(heading, mat, res, spec)
    sep = repmat('=', 1, 72);
    fprintf('\n%s\n%s\n%s\n', sep, heading, sep);
    fprintf('material: %s\n', mat.name);
    fprintf('L = %.2f in,  h = %.3f in (width),  b = %.3f in (thickness),  uniform bar\n', ...
        res.L, res.h, res.b);
    if mat.ductile
        slabel = 'yield';
    else
        slabel = 'ultimate';
    end
    fprintf('E = %.1f Msi,  nu = %g,  %s = %.0f ksi,  KIC = %.0f ksi*sqrt(in),  sfatigue = %.0f ksi\n', ...
        mat.E/1e6, mat.nu, slabel, mat.su/1e3, mat.KIC/1e3, mat.sfatigue/1e3);
    fprintf('\nStress and deflection analysis\n');
    print_check(sprintf('load point deflection = %.3f in', res.delta), res.delta >= spec.req_delta);
    fprintf('max normal stress = %.2f ksi (at the root; uniaxial, so equal to von Mises)\n', ...
        res.sigma/1e3);
    fprintf('max transverse shear = %.2f ksi (neutral axis, where bending stress is zero)\n', ...
        res.tau_max/1e3);
    fprintf('sensitivity = %.3f x 1e-3 in per in-lbf (%.4f in per ft-lbf)\n', ...
        res.sensitivity*1e3, res.sensitivity*12);
    fprintf('\nSafety factor results\n');
    print_check(sprintf('safety factor for strength = %.2f', res.Xo), res.Xo >= spec.req_Xo);
    print_check(sprintf('safety factor for crack growth = %.2f', res.XK), res.XK >= spec.req_XK);
    print_check(sprintf('safety factor for fatigue = %.2f', res.XS), res.XS >= spec.req_XS);
    fprintf('\nEnvironmental and economic factors\n');
    fprintf('weight = %.3f lb\n', res.weight);
    fprintf('material cost = %.2f\n', res.cost);
    fprintf('Recyclable, %s\n', mat.recyclable);
    fprintf('Resistance to fresh water corrosion, %s\n', mat.fresh_water_resistance);
    fprintf('machinability rating, %s\n', mat.machinability);
end
```
{% endraw %}
