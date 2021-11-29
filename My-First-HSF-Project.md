# A simple HSF project with one asset and one subsystem
To create a HSF simulation there are several key elements that must be defined:

1. The Simulation Parameters
2. The Task Deck
3. The System Model

In this case, we are going to build a simple model of a spacecraft in LEO with one subsystem.  The spacecraft will have an earth observing mission and the subsystem will be a camera.  We will have a hand full of targets we want to observe as the spacecraft is in orbit.  We will also rely on the orbital propagator built into HSF for the time being.

## Setting up the Simulation Scenario

All input files to HSF are written using XML.  Some tags are required, some are optional, and some are defined by the user for use in the simulation.  The first required XML file is one that describes the basics of the simulation scenario.  As such, this input file requires three XML tags with a few attributes.  They are:

    <SCENARIO scenarioName="myFirstHSFScenario">
	    <SIMULATION_PARAMETERS
		simStartJD="2459295.0"
		simStartSeconds="0.0"
		simEndSeconds="5504">
	    </SIMULATION_PARAMETERS>

	    <SCHEDULER_PARAMETERS
		maxNumSchedules="10"
		numSchedCropTo="5"
		simStepSeconds="15">
	    </SCHEDULER_PARAMETERS>
    </SCENARIO>

The <SCENARIO> tag allows you to name the scenario you are simulating and contains the two tags, <SIMULATION_PARAMETERS> and <SCHEDULE_PARAMETERS>.  Both tags contain three attributes.

The <SIMULATION_PARAMETRS> contains attributes that define the time span of the simulation.  The time span is defined by the start of the simulation `simStartJD` the start of the simulation given as a Julian Date.  The start of the simulation `simStartSeconds` in seconds relative to the `simStartJD` (usually this is 0.0 seconds).  Finally, the end of the simulation `simEndSeconds` in seconds relative to the `simStartJD` attribute.

In this case, the `simStartJD` is set to March 21st, 2021, at noon, UTC.  This start time is consumed by all environmental models in HSF.  The `simStartJD` may of may not be used by these models, but all output is relative to this date/time.

The `simStartSeconds` is set to 0.0 seconds, and the `simEndSeconds` is set to 5504 seconds since this approximately one orbit for our system in LEO (more on defining these parameters later).

The final child-tag of the <SCENARIO> tag is the <SCHEDULER_PARAMETERS> tag.  As described in the user guide, HSF uses a breadth-first search algorithm to build potential schedules.  Since the number of possible schedules can grow quickly, the user can set the maximum number of schedules that will be carried to the next time step, and the number of schedules that HSF will reset to if the maximum number of schedules is reached.  In this case, `maxNumSchedules` is set to 10 schedules, and `numSchedCropTo` is set to 5 schedules.  In this example, at the end of one simulation time step, if there are more than 10 possible schedules, HSF will crop the number of possible schedules to 5 schedules.  If there are only eight possible schedules, HSF will do carry all eight to the next simulation time step.

The last attribute of the <SCHEDULER_PARAMETERS> tag, `simStepSeconds` sets the fundamental simulation time step.  The HSF scheduler is implemented using a for loop that starts at `simStartSeconds`, ends at `simEndSeconds`, with a step size of `simStepSeconds`.  While this is the fundamental time step driving the simulation, please note that the subsystems you model can determine their own state at any time.

Build an XML file with the above tags named _myFirstHSFScenario.xml_.  Save the file in a folder containing the HSF executable.

## Setting up the Task Deck and set of Tasks

In HSF, a schedule is built by adding `Events` in time sequence.  An `Event` is created when an `Assest` can perform a `Task` at a given combination of simulation time and location or `Target`.  Therefore, we need to let HSF know all the possible `Tasks` the system _could_ perform.  This is an important caveat, just because a `Target` is added to the target deck does not ensure a `Task` associated with that `Target` can be scheduled as an `Event`.  We add all these tasks to an XML file known as the Target Deck.

Formally, a `Task` is defined as, _An action to be performed at a target, with limitations and suggestions for scheduling._  We'll get into this more in further tutorials, but here a task will be defined as a location (or Target) on the ground we want the satellite to take a picture of.  Each task will also have a value that will be used to drive the HSF scheduler.

The HSF Target Deck has the following tags and attributes:

    <TARGETDECK>
	    <TARGET
		TargetName = "imagetarget1"
		TargetType = "LocationTarget"
		Value = "3"
                TaskType = "IMAGING"
		MaxTimes = "10"
		>
		<DynamicState
			DynamicStateType = "STATIC_LLA"
			ICs = "[39.2945; -71.1559; 0]">
		</DynamicState>
	    </TARGET>
    </TARGETDECK>

In this case, there is only one target in the target deck, but we could simply add more targets to the target deck if we wanted.  A `Target` requires the `TargetName`, `TargetType`, `Value` attributes, and the <DynamicState> tag.  The `TargetName` is for convivence, the 'TargetType` is defined be the user and can be used by the subsystem models (more in next section), and `Value` is used by the Schedule Evaluator as part of the breadth first schedule building process.  The <Dynamic State> tag tells HSF about how the target can (or cannot) move around.  In this case, the `DynamicStateType' is set to `STATIC_LLA` meaning the target does not move (static) and is defined using components of Latitude, Longitude, and Altitude.  There are several other ways to define the <DynamicState> tag.

The <TARGET> tag attributes of `TaskType` and `MaxTimes` are consumed by the `Task` class.  The `TaskType` is similar to `TargetType` and can be used by the subsystem models to determine what the subsystem should do.  The `MaxTimes` attribute is there incase a task can only be performed a maximum number of times.  This is an older attribute of HSF and may become depreciated in future releases.

Create a Target Deck in the same folder as the Scenario file named _myFirstHSFDargetDeck.xml_.  Put 10 targets in the target deck with the following attributes:

| TargetName | TargetType | Value | TaskType | MaxTimes | DynamicStateType | ICs |
| --- | --- | --- | --- | --- | --- | --- |
| Image1 | LocationTarget | 3 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image2 | LocationTarget | 2 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image3 | LocationTarget | 1 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image4 | LocationTarget | 13 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image5 | LocationTarget | 10 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image6 | LocationTarget | 7 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image7 | LocationTarget | 8 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image8 | LocationTarget | 5 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image9 | LocationTarget | 9 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |
| Image10 | LocationTarget | 14 | IMAGING | 10 | STATIC_LLA | [39.2945; -71.1559; 0] |

## Setting up the System Model

Finally, we need to create a model file that is used to determine if a subsystem can perform a task.  In this tutorial, the system is a simple spacecraft is orbit taking pictures of the targets, but in general, the model you create can be far more complicated and is highly customizable by using python scripts.  We will start simple and add more capability in additional tutorials.

HSF system files contain the following XML tags and attributes:

    <MODEL>
      <ASSET assetName="Asset1">
        <DynamicState
			DynamicStateType="PREDETERMINED_ECI"
			ICs="[7378.137; 0.0; 0.0; 0.0; 6.02088; 4.215866]">
          <EOMS
				EOMSType="orbital_EOMS">
          </EOMS>
        </DynamicState>
        <SUBSYSTEM
			Type="Access"
			subsystemName = "Access">
        </SUBSYSTEM>
      </ASSET>
    </MODEL>

Create a HSF system model named