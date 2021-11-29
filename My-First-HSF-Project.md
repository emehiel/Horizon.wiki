# A simple HSF project with one asset and one subsystem
To create a HSF simulation there are several key elements that must be defined:

1. The Simulation Parameters
2. The Target Deck
3. The System Model

In this case, we are going to build a simple model of a spacecraft in LEO with one subsystem.  The spacecraft will have an earth observing mission and the subsystem will be a camera.  We will have a hand full of targets we want to observe as the spacecraft is in orbit.  We will also rely on the orbital propagator built into HSF for the time being.

All input files to HSF are written using XML.  Some tags are required, some are optional, and some are defined by the user for use in the simulation.  The first required XML file is one that describes the basics of the simulation scenario.  As such, this input file requires three XML tags with a few attributes.  They are:

    <SCENARIO scenarioName="testScenario">
	    <SIMULATION_PARAMETERS
		SimStartJD="2454680.0"
		SimStartSeconds="0.0"
		SimEndSeconds="3600">
	    </SIMULATION_PARAMETERS>

	    <SCHEDULER_PARAMETERS
		maxNumSchedules="10"
		numSchedCropTo="5"
		simStepSeconds="15">
	    </SCHEDULER_PARAMETERS>
    </SCENARIO>