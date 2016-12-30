* Modify the state.
	* Change state message within q_learning/msg.
	* Modify the state converter within q_learning/src/q_learning/state_converters/StateConverter.cpp
	* Change the input_size (Neural Network 1st layer size) parameter within q_learning/launch/simulator.launch
	* Change the prints in q_learning/src/q_learning/state_listeners/StateListener.cpp
* Modify the action.
	* Change the action message within q_learning/msg.
	* Change the action parameters within q_learning/launch/simulator.launch
* Modify the reward at src/q_learning/src/q_learning/reward_generators/RewardGenerator.cpp.
* Modify the map by creating a .build file and running simulation/src/simulation/Testbed > "2. Make a map".
	* Objects
		* Make a Rectangle: r 60 10 y
			* [shape] [length] [width] [perpendicular axis]
	* Modifications
		* Translate Previous Object: t 5 D
			* [modification] [distance] [Down direction]
* Modify the user parameters at q_learning/launch/simulator.launch.
	* Clear q_learning/logs, if necessary.
	* run: src/q_learning/scripts/Train.bash