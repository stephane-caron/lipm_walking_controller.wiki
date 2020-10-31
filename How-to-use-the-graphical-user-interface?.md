After executing instructions from the [Usage](https://github.com/stephane-caron/lipm_walking_controller#usage) section of the README, you should see the following windows:

### Initial state
![2019-09-03-104321_1920x1080_scrot](https://user-images.githubusercontent.com/1189580/64157945-ead71c80-ce37-11e9-9081-7936702c5fbc.png)
At startup, the controller is in the ``Initial`` state of its finite state machine (FSM), doing nothing but holding the robot posture.

### Standing state
Click on ``Start standing`` to go to the ``Standing`` state of the FSM and enable the stabilizer:
![2019-09-03-104332_1920x1080_scrot](https://user-images.githubusercontent.com/1189580/64157959-ef033a00-ce37-11e9-918f-4397806c43b9.png)
You can now select a footstep plan from the corresponding dialog.

### Walking states
Click on ``Start walking`` to execute the plan:
![2019-09-03-104336_1920x1080_scrot](https://user-images.githubusercontent.com/1189580/64157972-f4608480-ce37-11e9-81de-d0095650ca13.png)
While walking, the controller switches between the ``SingleSupport`` and ``DoubleSupport`` states of the FSM. Once walking is over, the FSM switches back to the ``Standing`` state.
