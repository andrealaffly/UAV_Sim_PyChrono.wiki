## Why a Control-Oriented Simulator for UAVs?

Here is a brief account of the rationale that led us to create [UAV_Sim_PyChrono](https://github.com/andrealaffly/UAV_Sim_PyChrono).  Any constructive feedback on this discussion is quite welcome. 

# Desired features of a simulator for testing and tuning control systems for UAVs

A simulator that supports both the testing and the tuning of control systems for UAVs should

- Closely capture the dynamics of the vehicle and its payload;
- Capture a variety of effects, ranging from contact forces and moments (as it occurs in sensor placement missions) to the deformability of components (as it occurs when transporting payloads connected by ropes) and the presence of fluid payloads with reasonably minimal effort on the user’s part;
- account for detailed geometric and inertial properties of the vehicle to be imported, for instance, from CAD models or other reliable sources; and
- be open-source to maximize transparency.