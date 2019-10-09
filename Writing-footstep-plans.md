Footstep plans are stored per robot model in the controller's [configuration
file](https://github.com/stephane-caron/lipm\_walking\_controller/blob/master/etc/LIPMWalking.conf.cmake).
Each plan specifies:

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

## Walking pattern generation

Footstep plans include some additional information that is forwarded to the walking pattern generator.

### Velocity references

Each contact in the plan can provide a reference velocity, which corresponds to the velocity that we would like the (center of mass of the) robot to have while this contact is the supporting one. For example, the default plan for walking forward with 20-cm long steps includes a reference:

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

### Cost function weights

Walking pattern generation is realized by [linear model predictive control](https://hal.inria.fr/inria-00390462/document) with a cost function that penalizes:

- ZMP deviation from a reference (default weight: 1000)
- CoM velocity deviation from a reference (default weight: 10)
- CoM jerk (default weight: 1)

These weights can be adapted to include additional problem knowledge. For example, in stair climbing phase durations are longer and height variations cause more lateral sway, and we found experimentally that walking pattern with less lateral sway (in practice: increase the lateral CoM velocity weight to 300) are better tracked. We do the same for lateral stepping.