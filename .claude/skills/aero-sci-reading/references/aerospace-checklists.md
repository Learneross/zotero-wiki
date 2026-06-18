# 01 Domain-Specific Aerospace Checklists

## 1. GNC / Attitude Control Papers

Check:

- Reference frames: inertial, body, orbital, LVLH, sensor frame
- Attitude representation: quaternion, Euler angle, DCM, MRP
- Dynamics: rigid body, flexible body, slosh, appendage coupling
- Actuators: reaction wheel, CMG, thruster, magnetic torquer
- Sensors: gyro, star tracker, sun sensor, magnetometer
- Disturbance torques: gravity gradient, aerodynamic, magnetic, solar radiation pressure
- Constraints: actuator saturation, pointing constraint, slew rate, fuel/energy
- Stability proof: Lyapunov, ISS, MPC feasibility, boundedness
- Validation: Monte Carlo, disturbance cases, initial attitude errors, noise cases

Reviewer questions:

1. Are coordinate frames consistently defined?
2. Is quaternion normalization handled?
3. Are actuator limits included?
4. Are disturbances realistic?
5. Does the method outperform strong baselines?

## 2. Aerospace Structure / Flexible Spacecraft Papers

Check:

- Modal truncation order
- Boundary conditions
- Damping model
- FEM validation
- Rigid-flexible coupling
- Sensor/actuator placement
- Mode spillover
- Thermal or aging uncertainty

Reviewer questions:

1. Why are these modes retained?
2. Is the modal truncation error discussed?
3. Is the damping physically identified or assumed?
4. Are flexible vibration and attitude motion coupled correctly?

## 3. Aerodynamics / CFD Papers

Check:

- Governing equations: Euler, RANS, LES, DNS
- Turbulence model
- Mesh independence
- Boundary conditions
- Reynolds/Mach number
- Validation against experiment
- Numerical scheme and convergence residual

Reviewer questions:

1. Is grid convergence shown?
2. Is turbulence model appropriate?
3. Are boundary conditions realistic?
4. Is validation sufficient?

## 4. Propulsion Papers

Check:

- Combustion model
- Chamber pressure
- Thrust coefficient
- Specific impulse
- Nozzle expansion
- Thermal constraints
- Experimental calibration

Reviewer questions:

1. Are performance metrics measured or simulated?
2. Are losses included?
3. Is uncertainty quantified?

## 5. Aerospace Radar / Remote Sensing Papers

Check:

- Signal model
- Geometry model
- Phase compensation
- Sampling condition
- Calibration method
- Resolution definition
- SNR/STNR/PSLR/ISLR metrics
- Motion compensation
- Atmospheric or propagation effects

Reviewer questions:

1. Is the imaging geometry exact or approximated?
2. Is calibration sufficiently described?
3. Are phase errors modeled?
4. Are artifacts explained?
5. Are resolution and accuracy distinguished?
