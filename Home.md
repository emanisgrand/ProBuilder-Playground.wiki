Welcome to the ProBuilder-Playground wiki!

The main steps to use the FSM framework can be summarized as follows:

1. Declare transitions and states in the `AdvanceFSM` class
2. Write the state classes inherited from the FSMState class, and then implement the `Reason` and `Act` methods
3. Write the custom `NPC` AI class inherited from `AdvanceFSM`
4. Create states from teh state classes, and then add transition and state pairs using the `AddTransition` method of the `FSMState` class
5. Add those states into the state list of the `AdvanceFSM` class, using the `AddFSMState` method
6. Call the `currentstate` variable's `Reason` and `Act` methods in the game update cycle

