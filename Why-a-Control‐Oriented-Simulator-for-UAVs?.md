Here is a brief account of the rationale that led us to create [UAV_Sim_PyChrono](https://github.com/andrealaffly/UAV_Sim_PyChrono).  Any constructive feedback on this discussion is quite welcome. 

# Desired features of a simulator for testing and tuning control systems for UAVs

A simulator that supports both the testing and the tuning of control systems for UAVs should

- closely capture the dynamics of the vehicle and its payload;
- capture a variety of effects, ranging from contact forces and moments (as it occurs in sensor placement missions) to the deformability of components (as it occurs when transporting payloads connected by ropes) and the presence of fluid payloads with reasonably minimal effort on the user’s part;
- account for detailed geometric and inertial properties of the vehicle to be imported, for instance, from CAD models or other reliable sources; and
- be open-source to maximize transparency.

# Available simulators (as of 2025)

## The MATLAB UAV Toolbox
The [MATLAB® UAV Toolbox®](https://www.mathworks.com/products/uav.html) offers a compelling solution for less experienced users, since it seamlessly integrates sufficiently realistic computer graphics with the comfortable interface of Simulink and the vast array of MATLAB's functions. The realism of the underlying physics engines is relatively low because they are based on the direct implementation of Newton’s and Euler’s laws under rigid model assumptions. The underlying physics engine can be improved by the user. These ad-hoc modifications, however, are typically the result of direct implementations of analytical models, based on the application of fundamental physical principles to free rigid body models. Hence, the UAV Toolbox is very good to test control algorithms, but it appears unsuitable for advanced testing and tuning of control systems in challenging missions involving unknown payloads and interactions with the environment.

## AirSim
[AirSim®](https://microsoft.github.io/AirSim/) is a Microsoft®-developed platform based on the [PhysX®](https://developer.nvidia.com/physx-sdk) physics engine and [Unreal Engine®](https://www.unrealengine.com/en-US). This software package demonstrates exceptional rendering capabilities, and its strength lies in the ability to generate highly reliable on-board camera data for use in deep learning, computer vision, and reinforcement learning algorithms. However, being based on PhysX, its dynamic model is unable to describe the UAV behavior accurately since, for example, it does not take into account the Coriolis force; see this [reference](https://ieeexplore.ieee.org/document/7139807). The underlying physics engine can be improved by ad-hoc modifications, which are usually the result of direct implementations of analytical models based on the direct application of first principles of physics on rigid bodies. Therefore, AirSim is an exceptional tool to rest guidance and vision-based navigation solutions, but it appears unsuitable for advanced testing and tuning of control systems in challenging missions involving unknown payloads and interactions with the environment.

## FlightGear
[FlightGear®](https://www.flightgear.org/) is an advanced flight simulator developed mainly for fixed-wing aircraft. One of the underlying flight dynamics models is [JSBSim®](https://jsbsim.sourceforge.net/), which lays its foundations on data from look-up tables produced by means of experimental data. [YASim®](https://wiki.flightgear.org/YASim) is another flight dynamics model that can be used in FlightGear, and, although it does not consider experimental data, it exploits the geometric and inertia characteristics of the aircraft to compute the forces and moments acting on it. Undoubtedly, FlightGear provides a good simulator for aircraft, but it lacks important features like the possibility to take contacts into account. Additionally, modeling deformable parts, such as ropes, is not yet possible.

## RotorS
[RotorS](https://github.com/ethz-asl/rotors_simulator) is a micro-aerial vehicle simulation framework designed to test estimators and controllers for multi-rotor UAVs and produce results that are sufficiently close to those that could be obtained from actual experiments. RotorS relies on the [Gazebo®](https://gazebosim.org/api/sim/9/physics.html) physics engine, which is unable to simulate collisions with good accuracy and the dynamics of deformable objects and fluid-solid interactions.

## Flightmare and FlightGoggles
[Flightmare](https://github.com/uzh-rpg/flightmare) and [FlightGoggles](https://github.com/mit-aera/FlightGoggles) appear to be the two most advanced simulators developed specifically for multi-rotor UAVs. The high fidelity of these two simulators is ensured by the fact that they require the collection of data on the UAV using a motion capture system and the IMU aboard the aircraft to emulate. Thus, Flightmare and FlightGoggles are unsuitable for testing a controller’s performance before any experimental attempt.

### Why PyChrono as a physics engine?
[Chrono](https://projectchrono.org/) and its Python-wrapped version are explicitly designed to accurately simulate the dynamics of multi-body systems, including multi-body interactions, the effect of elastic elements, and solid-fluid interactions. As shown on their website, there is a very tight concordance of results produced by Chrono and results produced by MSC Adams® and experiments.  Furthermore, PyChrono is considered state-of-the-art in the terrestrial robotics community. 
