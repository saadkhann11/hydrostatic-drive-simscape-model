# Hydrostatic Drive with Vehicle Dynamics (Simulink / Simscape Fluids)

A Simulink model of a closed-circuit **hydrostatic travel drive** for a heavy vehicle (21.7 t, two axle units). It is built with Simscape Fluids (Isothermal Liquid). A diesel engine drives a variable-displacement pump that feeds two variable-displacement hydromotors. A vehicle dynamics subsystem couples the vehicle's mass, grade and rolling resistance back into the motor load.

![Top level of the model](docs/images/model-top.png)

## What the model contains

**Hydraulic circuit**
- Variable-displacement pump with speed-dependent swash control, driven by a diesel engine model with constant-speed control
- Two variable-displacement hydromotors with high-pressure-dependent displacement control. The motors swash out above the control-start pressure.
- Charge (boost) pump with charge check valves
- Pressure relief valves on both main lines
- Flushing valve that switches automatically to whichever side is currently low pressure, to cool the main circuit
- Pressure, flow and shaft-speed sensors with scopes for pA, pB, pHD, Vg and speed

**Vehicle dynamics (`Fahrzeugdynamik` subsystem)**
![Vehicle dynamics subsystem](docs/images/vehicle-dynamics.png)

- Solves m·ẍ + F_resist(v) = F_traction with true integrator states for acceleration, velocity and distance
- Traction force comes from the delivered motor torque: T = pHD·Vg / 2π, and F_traction = 2T / r
- Resistance is grade plus rolling resistance. Grade, rolling resistance, mass and tyre radius are all inputs.
- The load torque fed back to each hydromotor includes the inertial term: M = (F_resist + m·ẍ)·r / 2

**Diesel engine with closed-loop speed control**

![Engine speed control](docs/images/engine-speed-control.png)

**Signal flow**

```mermaid
flowchart LR
  E[Diesel engine] --> P[Variable pump]
  P --> HM[2x hydromotor]
  HM -- pHD, Vg --> T[Traction force]
  T --> VD[Vehicle dynamics<br/>m·ẍ = F − F_resist]
  VD -- ẍ, v --> L[Load torque per motor]
  L --> HM
```

## Verification

[`docs/Hand_Calculation_and_Implementation.pdf`](docs/Hand_Calculation_and_Implementation.pdf) explains the implementation and works through the load torque by hand. For a 2 % grade and 0.3 % rolling resistance, the static load is about 514 Nm per motor at the wheel radius.

## Current status

The model runs for the full 20 s in R2025b. At the default settings (1500 rpm, 2 % grade) the high pressure settles near 33 bar and the motors stay at minimum displacement (14.3 cm³/rev).

The traction force is calculated directly from motor shaft torque, without the 51.44:1 gear ratio used in the driveline. At these settings it is therefore too small to hold the grade, and the vehicle dynamics subsystem shows the vehicle rolling backwards. The load torque is applied on the wheel side of the gear, so it does not need the ratio. Including the ratio in the traction force and re-validating the closed loop is the next step.

## Requirements

- MATLAB / Simulink R2025b or newer
- Simscape, Simscape Fluids and Simscape Driveline

## How to run

Open `model/HydrostaticDrive.slx` and run the simulation. Set the engine speed, grade (`Steigung %`), rolling resistance (`Rollwiderstand in %`) and direction (forward = +1, reverse = −1) from the top-level blocks. The scopes show the pressures, displacement, speed in km/h and distance.

Block labels are in German (Steigung = grade, Rollwiderstand = rolling resistance, Nachspeisung = charge flow, DBV = pressure relief valve, Fahrzeugdynamik = vehicle dynamics).

---
Vehicle dynamics coupling, load-torque model and verification by **Saad Khan**. The base hydrostatic circuit comes from the client's existing model and is shared with permission.
