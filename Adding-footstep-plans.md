Footstep plans are stored per robot model in the controller's [configuration
file](https://github.com/stephane-caron/lipm\_walking\_controller/blob/master/etc/LIPMWalking.conf.cmake).
Each plan specifies:

- Phase durations for single and double support
- Apex height for swing foot trajectories
- Sequence of alternating left and right foot contacts

A simple example is the "warmup" plan, which we use to release the internal
forces that accumulate when putting the robot on the ground under stiff state
holding. It consists of one step per leg, thus four contacts:

```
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

# Pattern generator settings

TODO: tuning MPC weights.
