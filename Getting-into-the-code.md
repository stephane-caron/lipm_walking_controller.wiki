The LIPM walking controller is built with the [mc\_rtc](https://gite.lirmm.fr/multi-contact/mc_rtc) framework.

## Main functions

In mc\_rtc, the role of a controller is to initialize and update a set of *tasks* for whole-body control. These tasks are in turn used to formulate and solve an inverse-kinematics or inverse-dynamics quadratic program (QP) using the [Tasks](https://github.com/jrl-umi3218/Tasks/) library. Solving the QP provides joint torques that are sent directly to torque-controlled robots, or joint accelerations that are integrated into positions and sent to position-controlled robots. All of this is done automatically by the framework, so that the only task of a controller is to update... tasks.

In an mc\_rtc controller, there are two main functions:

- [Controller::Controller()](https://github.com/stephane-caron/lipm_walking_controller/blob/3dd1ff0aa7907f60cd805548fc7e8333abf58351/src/Controller.cpp#L29) initializes tasks and internal objects such as, in this controller, the [stabilizer](https://github.com/stephane-caron/lipm_walking_controller/blob/master/src/Stabilizer.cpp) and [walking pattern generator](https://github.com/stephane-caron/lipm_walking_controller/blob/master/src/ModelPredictiveControl.cpp).
- [Controller::run()](https://github.com/stephane-caron/lipm_walking_controller/blob/3dd1ff0aa7907f60cd805548fc7e8333abf58351/src/Controller.cpp#L527) is the main function which is called at every control cycle. When this function returns, all tasks should have been updated properly.

## Main controller attributes

The ``Controller`` class has some main attributes that you will see everywhere in the code:

- ``controlRobot()``: robot state output by the QP-based whole-body controller
- ``mpc()``: model-predictive-control problem solver used for walking pattern generation
- ``pendulum()``: holds the reference state (CoM position, velocity, ZMP, ...) from the walking pattern 
- ``preview``: current solution trajectory from the walking pattern generator
- ``plan``: current footstep plan
- ``realRobot()``: estimated robot state
- ``stabilizer()``: balance feedback control component that updates task targets

As a general rule, look out for documentation in [header files](https://github.com/stephane-caron/lipm_walking_controller/tree/master/include/lipm_walking).

## Finite state machine

The last instruction in the controller's ``run()`` function calls ``mc_control::fsm::Controller::run()``, which runs the main function of the current state in the finite state machine (FSM). Check out how the FSM works in the [FSM wiki page](https://gite.lirmm.fr/multi-contact/mc_rtc/wikis/FSMController). The four states in the walking controller's FSM are described in the [[Graphical user interface]] guide:

- ``Initial``: nothing happens yet and the robot just holds its posture.
- ``Standing``: the user clicked on "Start standing", the stabilizer is now on.
- ``SingleSupport``: the robot is walking, currently in single support phase.
- ``DoubleSupport``: the robot is walking, currently in double support phase.

If you just want some balance control without walking, you can modify the ``Standing`` state to suit your needs.

If you want the robot to do something while walking, you can extend the FSM and execute your new states [in parallel](https://gite.lirmm.fr/multi-contact/mc_rtc/wikis/FSMController#parallel) with ``SingleSupport`` and ``DoubleSupport``.
