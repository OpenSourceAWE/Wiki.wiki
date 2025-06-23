# AWE Software Overview

## Julia Kite Power Tools

### Simulation software

- Aeromechanical model: [KiteModels.jl](https://github.com/ufechner7/KiteModels.jl)  
Main [issue](https://github.com/ufechner7/KiteModels.jl/issues/164)
- Aerodynamic model: [VortexStepMethod.jl](https://github.com/Albatross-Kite-Transport/VortexStepMethod.jl)  
Main [issue](https://github.com/Albatross-Kite-Transport/VortexStepMethod.jl/issues/174)
- Winch model: [WinchModels.jl](https://github.com/arepenarete/WinchModels.jl)
- Atmospheric model: [AtmosphericModels.jl](https://github.com/aenarete/AtmosphericModels.jl)
- 3D viewer and GUI: [KiteViewers.jl](https://github.com/aenarete/KiteViewers.jl)
- Plotting: [ControlPlots.jl](https://github.com/aenarete/ControlPlots.jl)
- Settings, logging and coordinate system transformations: [KiteUtils.jl](https://github.com/aenarete/ControlPlots.jl)

### Tutorials
- For learning to create mechanical models with [ModelingToolkit.jl](https://docs.sciml.ai/ModelingToolkit/stable/), have a look at [Tethers.jl](https://github.com/ufechner7/Tethers.jl)

### Control software
- the old repository [KiteControllers.jl](https://github.com/aenarete/KiteControllers.jl), providing a flight-path controller and flight-path planner for pumping mode of operation; while the code works for the KPS4 kite model, it is somewhat outdated. It needs a lot of manual tuning if you want to use a different wing.
- the package [WinchControllers.jl](https://github.com/OpenSourceAWE/WinchControllers.jl)
- TODO: create a new repo `SimpleKiteControllers.jl`  
One of the first things to implement would be a path-following controller.

An alternative approach is being developed in the package [KitePredictiveControl.jl](https://github.com/Albatross-Kite-Transport/KitePredictiveControl.jl) .

## Other open source software

### Simulation and Optimization
#### Three rotating wings
A simulator for a particular kind of TRPT type. TRPT airborne wind energy is a class of windmills that are airborne and where the power of the flying part of the windmill is transferred using torque transfer through a tensile shaft. 
This particular class of TRPT consists of a soft shaft (possibly with compression rods) and a number of kites rotating in a single layer, connected through a bridle, flying in a ring. And all the kites are of the same type.
- https://github.com/tallakt/TRPTSim (Implemented in Julia)

#### MegAWES (rigid wing, pumping mode of operation)
MegAWES is a Matlab/Simulink model of an airborne wind energy (AWE) system based on a tethered rigid wing that is operated in pumping cycles producing multiple megawatt of electricity. The framework is a further development of the graduation project of Dylan Eijkelhof which was jointly supervised by TU Delft, ETH Zurich and DTU. The ultimate purpose is to provide a reference model of a megawatt-range AWE system and a computational framework to simulate its operation.

https://github.com/awegroup/MegAWES

#### AWEBox
AWEbox is a Python toolbox for modelling and optimal control of multiple-kite systems for Airborne Wind Energy (AWE). It provides interfaces that aim to take away from the user the burden of

- generating optimization-friendly system dynamics for different combinations of modeling options.
- formulating optimal control problems for common multi-kite trajectory types.
- solving the trajectory optimization problem reliably
- postprocessing and visualizing the solution and performing quality checks
- tracking MPC design and handling for offline closed-loop simulations

The main focus of the toolbox are rigid-wing, lift- and drag-mode multiple-kite systems.

https://github.com/awebox/awebox

### Kite State Estimation
The following project implements an estimator, which would be in particular useful to estimate the wind speed at the kites:
https://github.com/ocayon/EKF-AWE/tree/main (Implemented in Python)

It currently only supports LEI kites in pumping mode of operation. Furthermore, it is not yet integrated with `KiteModels.jl`.
