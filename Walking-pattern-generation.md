Walking pattern generation produces a dynamically-consistent reference trajectory that will be tracked by feedback control on the real robot. In this controller, reference trajectories consists of center of mass (CoM) and swing foot targets sent to the whole-body controller. They can be configured via _footstep plans_ in the main [configuration
file](https://github.com/stephane-caron/lipm\_walking\_controller/blob/master/etc/LIPMWalking.conf.cmake).

## Footstep plans

Footstep plans are stored per robot model in the configuration file. Each plan specifies:

- Phase durations for single and double support
- Apex height for swing foot trajectories
- Sequence of alternating left and right foot contacts

A simple example is the "warmup" plan, which we use to release the internal
forces that accumulate when putting the robot on the ground under stiff state
holding. It consists of one step per leg, thus four contacts:
```json
"warmup":
{
  "double_support_duration": 0.1,
  "single_support_duration": 0.7,
  "swing_height": 0.04,
  "contacts":
  [
    { "pose": { "translation": [0.035, -0.09, 0.0] }, "surface": "RightFootCenter" },
    { "pose": { "translation": [0.035,  0.09, 0.0] }, "surface": "LeftFootCenter"  },
    { "pose": { "translation": [0.035, -0.09, 0.0] }, "surface": "RightFootCenter" },
    { "pose": { "translation": [0.035,  0.09, 0.0] }, "surface": "LeftFootCenter"  }
  ]
}
```
The first two contacts are always the same, usually foot positions of the robot
in its reference half-sitting configuration, and will be adapted at run time by
the controller. The third and four contacts keep foot center frames at the same
location so that the robot steps in place.

## Center-of-mass trajectory

### Velocity references

Footstep plans include some additional information that is forwarded to the walking pattern generator. For starters, each contact in the plan can provide a reference velocity, which corresponds to the velocity that we would like the (center of mass of the) robot to have while this contact is the supporting one. For example, the default plan for walking forward with 20-cm long steps includes a reference:

```json
"forward_20cm_steps":
{
  "double_support_duration": 0.1,
  "single_support_duration": 0.7,
  "swing_height": 0.04,
  "contacts":
  [
    { "pose": { "translation": [0.0, -0.1, 0.0] }, "ref_vel": [0.0, 0.0, 0.0], "surface": "RightFootCenter" },
    { "pose": { "translation": [0.0,  0.1, 0.0] }, "ref_vel": [0.0, 0.0, 0.0], "surface": "LeftFootCenter" },
    { "pose": { "translation": [0.2, -0.1, 0.0] }, "ref_vel": [0.1, 0.0, 0.0], "surface": "RightFootCenter" },
    { "pose": { "translation": [0.4,  0.1, 0.0] }, "ref_vel": [0.2, 0.0, 0.0], "surface": "LeftFootCenter" },
    { "pose": { "translation": [0.6, -0.1, 0.0] }, "ref_vel": [0.2, 0.0, 0.0], "surface": "RightFootCenter" },
    { "pose": { "translation": [0.8,  0.1, 0.0] }, "ref_vel": [0.1, 0.0, 0.0], "surface": "LeftFootCenter" },
    { "pose": { "translation": [1.0, -0.1, 0.0] }, "ref_vel": [0.0, 0.0, 0.0], "surface": "RightFootCenter" },
    { "pose": { "translation": [1.0,  0.1, 0.0] }, "ref_vel": [0.0, 0.0, 0.0], "surface": "LeftFootCenter" }
  ]
}
```

### Model predictive control

Center of mass trajectories are computed by [linear model predictive control](https://hal.inria.fr/inria-00390462/document) with a cost function that penalizes:

- ZMP deviation from a reference (default weight: 1000)
- CoM velocity deviation from a reference (default weight: 10)
- CoM jerk (default weight: 1)

These weights can be adapted to include additional problem knowledge. For example, in stair climbing phase durations are longer and height variations cause more lateral sway, and we found experimentally that walking pattern with less lateral sway (in practice: increase the lateral CoM velocity weight to 300) are better tracked. Thus, the configuration for this plan includes:

```json
"mpc":
{
  "weights":
  {
    "jerk": 1.0,
    "vel": [10.0, 300.0],
    "zmp": 1000.0
  }
}
```

We do the same for lateral stepping.

## Phase durations

Phase durations determine significantly how dynamic your walking pattern is. Initial and final DSP durations are usually longer so that the robot has enough time to build up and clear out linear momentum, respectively. They can be configured with the following parameters:

- ``init_dsp_duration``
- ``single_support_duration``
- ``double_support_duration``
- ``final_dsp_duration``

## Swing foot trajectory

Swing foot trajectories are computed by polynomial interpolation. They consist of three phases:

- Takeoff: foot is lifted to break contact without sliding on it
- Aerial phase: foot is in the air and translates towards its target
- Landing: foot translates along the target normal to establish contact

The total duration of all three phases is the single support duration. Their shape and durations can be configured with the following parameters:

- ``takeoff_duration``: must be less than ``single_support_duration``
- ``takeoff_pitch``: ankle pitch offset to generate a toe-off motion
- ``swing_height``: apex height of the trajectory
- ``landing_duration``: must be less than ``single_support_duration``
- ``landing_pitch``: ankle pitch offset to generate a heel-strike motion

These parameters apply to the whole plan when they are provided at the root of the plan dictionary. They can also be given in the ``swing`` field of a given contact: in this case, parameters apply to the swing foot trajectory _starting from_ this contact. For example, in stair climbing with a leading left leg, right swing foot trajectories include toe-off:

```json
{
  "surface": "RightFootCenter",
  "pose": { "translation": [0.24,  -0.09, 0.185] },
  "swing": { "takeoff_offset": [-0.03, 0.0, 0.0], "takeoff_pitch": 0.6 }
},
```
