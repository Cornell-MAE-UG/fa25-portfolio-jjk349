---
layout: project
title: Fluid-Mechanical Dissection
description: Taking apart a Hydro-Gear hydraulic wheel motor and analyzing the fluid mechanics that make it turn.
image: /assets/images/fluid-dissection/disassembled-motor.jpg
authors: Davis Rattansvija, Gavin Sneyd, James Kurtis, James King, Aryaman Roongta
math: true
---
## The Motor

We took apart a Hydro-Gear HGM-E LSHT wheel motor. It is a fixed-displacement hydraulic motor that converts hydraulic energy into mechanical energy, and it is designed for low-speed, high-torque operation. Fluid enters from an external high-pressure source or pump and exits at a lower pressure, and that pressure difference produces the torque that rotates the output shaft.

## What's Inside

These are the main parts we found inside the motor and what each one does:

- **Gearwheel set:** the hydraulic displacement mechanism
- **Distributor plate:** fluid distribution passages
- **Disc valve:** directs fluid to the appropriate chambers
- **Cardan shaft:** mechanical coupling and valve synchronization
- **Motor shaft:** mechanical output

<figure>
  <img src="{{ '/assets/images/fluid-dissection/disassembled-motor.jpg' | relative_url }}" alt="The motor laid out in pieces, each labeled by hand" loading="lazy">
  <figcaption>The disassembled motor: motor shaft and cardan shaft, main housing, spring washer and balance plate, disk valve, distributor plate, gearwheel set and end cap</figcaption>
</figure>

## Incompressible Flow

Oil fills the pockets in the geroler. Oil is used because it lubricates the motor and is approximately incompressible, and the incompressible flow model is what determines how a geroler motor operates: rather than compressing, the oil's pressure increases when the volume of its container decreases.

<figure>
  <img class="narrow" src="{{ '/assets/images/fluid-dissection/geroler-oil-pockets.jpg' | relative_url }}" alt="The geroler with its oil-filled pockets colored blue" loading="lazy">
  <figcaption>Oil fills the pockets in the geroler (blue)</figcaption>
</figure>

Fluid flows into the high-pressure region of the geroler and out of the low-pressure region. The pressure differential between the geroler pockets causes the star gear to rotate, and the disk valve then exposes the high-pressure fluid to the low-pressure outlet.

Applying mass conservation with the Reynolds transport theorem to a pocket:

$$\frac{d}{dt}\int_V \rho \, dV + \int_S \rho \, (\vec{u} \cdot \hat{n}) \, dA = 0$$

Constant density turns this into a volume conservation equation:

$$\frac{dV}{dt} + \int_S (\vec{u} \cdot \hat{n}) \, dA = 0$$

The control surface is defined both by solids (the star and the cavity walls) and by the openings to the disk valve. The no-penetration ansatz tells us that no fluid crosses the parts of the control surface that are physical walls, so all of the velocity flux over the boundary is flow through the inlets and outlets in the disk valve:

$$\frac{dV}{dt} = -\int_S (\vec{u} \cdot \hat{n}) \, dA$$

For each pocket of the gerotor, this relates the flow rate to the rotation rate:

$$\frac{dV}{dt} = Q_{in} - Q_{out}$$

<div class="gallery" style="--cols: minmax(0, 1.78fr) minmax(0, 1.39fr)">
  <img src="{{ '/assets/images/fluid-dissection/gerotor-and-shaft.jpg' | relative_url }}" alt="Fitting the shaft into the gerotor during the teardown" loading="lazy">
  <img src="{{ '/assets/images/fluid-dissection/housing-and-shaft.jpg' | relative_url }}" alt="The main housing with the shaft in place" loading="lazy">
</div>

## Commutator Timing

The distributor plate is fixed, and the disc valve rotates with the shaft. The timing pairs each growing chamber with high pressure and each shrinking chamber with low pressure, and this combination maximizes work:

$$W = \oint p \, dV = \int_{\text{growing}} p \, dV + \int_{\text{shrinking}} p \, dV$$

- Growing ($$dV > 0$$) at high pressure
- Shrinking ($$dV < 0$$) at low pressure

<div class="gallery" style="--cols: minmax(0, 1.04fr) minmax(0, 0.75fr)">
  <figure>
    <img src="{{ '/assets/images/fluid-dissection/disc-valve.jpg' | relative_url }}" alt="The disc valve, a toothed steel ring" loading="lazy">
    <figcaption>Disc valve</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/fluid-dissection/distributor-plate.jpg' | relative_url }}" alt="The distributor plate with its ring of fluid ports" loading="lazy">
    <figcaption>Distributor plate</figcaption>
  </figure>
</div>

## Reynolds Number Through the Distributor Plate

$$Re = \frac{\rho U L}{\mu}$$

| Variable | Meaning | Value |
|---|---|---|
| ρ | Oil density | 870 kg/m³ |
| μ | Dynamic viscosity | 0.031 Pa·s |
| *L* | Port inner diameter | 0.6 in = 0.01524 m |
| *Q* | Flow rate | 40 L/min = 6.67 × 10⁻⁴ m³/s |
| *A* | Port area, π*L*²/4 | 1.82 × 10⁻⁴ m² |
| *U* | Mean velocity, *Q*/*A* | 3.66 m/s |

$$Re = \frac{(870)(3.66)(0.01524)}{0.031} \approx 1{,}560$$

This Reynolds number corresponds to laminar flow, which helps minimize turbulent mixing and the associated pressure losses as hydraulic oil passes through the distributor plate. This allows more of the supplied hydraulic pressure to reach the working chambers, where it can be converted into mechanical torque.

## Equations That Govern Performance

### Rotational speed

Relates the oil flow rate entering the motor to the rotational speed of the output shaft. With a fixed displacement $$V_d$$, the volume per revolution:

$$Q = \frac{dV}{dt}, \qquad V_d = \frac{V}{\text{revolution}}, \qquad N = \frac{Q}{V_d}$$

This assumes no internal leakage.

### Output torque

Describes how the pressure difference across the gearwheel chambers generates torque:

$$W_{hyd} = \Delta p A(d) = \Delta p V_d, \qquad W_{mech} = T\theta = T(2\pi)$$

Setting $$W_{hyd} = W_{mech}$$ gives

$$T = \frac{\Delta p V_d}{2\pi}$$

This assumes all hydraulic work is converted into rotational work, neglecting friction and leakage.

### Conservation of power

Describes the conversion of hydraulic input power into mechanical rotational power:

$$P_{hyd} = \Delta p Q, \qquad P_{mech} = T\omega, \qquad P_{hyd} = P_{mech} \;\Rightarrow\; \Delta p Q = T\omega$$

This assumes 100% efficiency.

## Comparison: Hydraulic Jack

A hydraulic jack works on the same principles as our motor but produces a different kind of motion.

### Hydraulic jack

- Converts hydraulic energy into linear lifting motion
- Made up of a hydraulic cylinder, reservoir and pump
- Piston force is determined by pressure multiplied by piston area
- Used to lift vehicles, heavy machinery, and other loads

### Hydraulic motor

- Converts hydraulic energy into continuous rotational torque
- Uses rotating internal components (gerotor/rotor and chambers)
- Flow rate determines rotational speed; pressure differential determines torque
- Used to drive machinery, wheels, fans, and other rotating equipment

### Similarities

- Both operate using pressurized, nearly incompressible hydraulic oil
- Both rely on Pascal's law to transmit pressure through the fluid
- Both use pressure differences to transfer energy and perform mechanical work
- Both convert hydraulic energy into mechanical energy

## Why Not Use a Turbine?

### Turbine

- Extracts energy from fluid velocity
- Best suited for continuous flow with appropriate head and flow rate
- Specific speed: 0.3–5

### Hydraulic motor

- Uses the pressure differential across enclosed chambers
- Produces high torque at low RPM
- Fixed displacement provides predictable torque
- Extremely low specific speed

A wheel motor needs high torque at low speed, which is what a fixed-displacement hydraulic motor delivers.

## Data Sheets

1. Toro, publication 29739. [toro.com/getpub/29739](https://www.toro.com/getpub/29739)
2. Hydro-Gear, *HGM-10E, HGM-15E, HGM-18E, HGM-24E LSHT Wheel Motor Service and Repair Manual* (BLN-52198). [PDF on mymowerparts.com](https://mymowerparts.com/pdf/Hydro-Gear-Transmission-Transaxle-Service-Repair-Manuals/HGM-10E%20HGM-15E%20HGM-18E%20HGM-24E%20LSHT%20Wheel%20Motor%20BLN-52198%20Hydro%20Gear%20Service%20and%20Repair%20Manual.pdf)
