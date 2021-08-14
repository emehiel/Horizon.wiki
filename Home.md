

# Welcome to the Horizon wiki!
## Super Quick Start Guide
The Horizon Simulation Framework is a modeling and simulation tool which takes models, targets, and constraints and outputs possible solutions to achieve those targets within the constraints. To run a simulation, you need three xml input files: 

1. Simulation (and scheduler) parameters (JD0, startTime, endTime, simStepSize, numSchedulesToCrop, maxNumSchedules [before scheduler crops])
2. Target deck, where each target contains (targetName, targetType, taskType, value [cost fnc], maxTimes [it can be targerted], dynamicState)
3. Model parameters including: initial conditions, environmental parameters(EoM, environment), subsystems(ICs, parameters, constraints), dependencies

The result of running the Horizon Framework for a given set of models is the state data associated with each system model at each time step of the simulation.
### System Requirements
The Horizon Simulation Framework has been designed to work with the Windows operating system. During development, the Horizon Team at California Polytechnic State University, San Luis Obispo, (Cal Poly, SLO) used Microsoft Visual Studio Community Edition/VS19.  

## An Example
The Horizon Simulation Framework was created alongside with it’s test case—Aeolus. While the built in subsystem models and accompanying targets are specific to Aelous, small modifications can be made to model similar missions, and with an understanding of HSF, any model and mission can be synthesized and simulated. 
The Aeolus mission is a simple one: image as many targets as possible and downlink the data when needed in one orbit of 6307 seconds. Aeolus is a two satellite constellation with both satellites starting on opposite ends of the globe from each other and with opposite velocity vectors. The subsystems that make up each satellite includes the Attitude, Determination and Control (ADCS), Communication (COMM), Earth Observing Sensor (EO Sensor), Solid State Data Recorder (SSDR) and Power. These subsystems were modeled as described in Chapter 3. In order to create a system from subsystems, HSF provides the basic infrastructure to define constraints on the performance of the system and inter-dependencies between subsystem, as well as maintain state data. A constraint is a limitation placed on a subsystem that dictates the functional bounds of the model. For example, the power subsystem may have a constraint that the battery depth of discharge is not allowed to surpass 70%. A dependency is an interface used to communicate data between subsystems, so that a subsystem with a dependency may calculate its state from its dependent subsystem. An example of this is that the power subsystem must know how much power the ADCS required to complete the current task. Lastly, the state is maintained at a system level with each subsystem propagating its own state. The details of these fundamental elements will be discussed in the chapters that follow.

### Join Us!
We love modeling and simulation. We hope you do too. Please take a look at our M&S framework. If you'd like to contribute to Horizon, see the [Projects Tab](https://github.com/emehiel/Horizon/projects) for ideas to get started and read the contribution guidelines.  We're thinking about Model Based Systems Engineering and using modeling and simulation as a means of requirement verification. The code is unit and integration tested and is open source.