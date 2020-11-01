The controller computes walking trajectories by solving quadratic programs for model predictive control (MPC). The formulation of this MPC problem comes from Pierre-Brice Wieber's group and uses CoM jerk as control inputs/optimization variables. See for instance [this paper](https://hal.inria.fr/hal-01418355/document) for details.

### Formulation of the model predictive control problem

One important point in this formulation is that ZMP constraints are *only* added with single support phase (SSP) contact areas (see [this comment](https://github.com/stephane-caron/lipm_walking_controller/blob/b45a6caffe13b86619c2e87e8aa82148d637cdf0/src/ModelPredictiveControl.cpp#L155) in the construction of the mapping ``indexToHrep`` from timestep index to ZMP inequalities). In a typical use case:

- Single support phase (SSP) duration is 0.7 s
- Double support phase (DSP) duration is 0.1 s
- MPC discretization timestep is 0.1 s

During DSP, the ZMP is strongly encouraged (highest weight in the objective function) to track a linear interpolation from one ankle frame to the next, but it is not constrained by inequalities. The motivation for this is that computing these inequalities adds complexity (need to run an additional convex hull or polyhedral projection), potentially slow down the optimization (especially if we try to compute a conservative area for stair climbing with ZMP height variations, as in _e.g._ [Section IV of this paper](https://hal.archives-ouvertes.fr/hal-01349880/document)), and are rarely violated in practice.

The ZMP trajectory obtained by solving the MPC problem is continuous and (roughly) piecewise linear. In the [version from the University of Rome](https://arxiv.org/pdf/1901.08505.pdf), which parameterizes trajectories in ZMP velocity rather than CoM jerk, it is exactly piecewise linear. Next, by convexity of the support area, a necessary and sufficient condition to ensure that the ZMP lies inside the area during DSP is that (1) it lies in the previous SSP area at the beginning of DSP and (2) it lies in the next SSP area at the end of DSP. Then, at every discretized MPC time step, we end up only checking SSP areas.

For historical details, the controller adopted the "no DSP inequality" simplification as of [2a1220d](https://github.com/stephane-caron/lipm_walking_controller/commit/2a1220daa1f87556cc86fc2e3efc8de8c8b4f30b). This explains why there is no difference between horizontal walking and stair climbing in this MPC: as long as foot contacts are horizontal, they need not be coplanar and we don't have to decide in which plane to consider the ZMP during DSP.

### Can I try modeling ZMP height variations during stair climbing?

Absolutely. A great way to add vertical height variations to the MPC of this controller and is described in [this paper](https://hal.inria.fr/hal-01418355/document). It is also a linear MPC problem so you can keep the solver and only update the matrix and vector calculations.

### Can we use the ZMP for non-horizontal contacts?

Yes we can! The [ZMP of a wrench](https://scaron.info/teaching/zero-tilting-moment-point.html) is actually an axis rather than a point. We can intersect it with a plane to obtain a point for practical purposes, but it is not necessary and other parameterizations such as the [eCMP or VRP](https://doi.org/10.1109/TRO.2015.2405592) do not resort to that. When walking on flat floor, taking this plane as the floor plane has practical advantages (for instance, the ZMP support area then becomes the convex hull of ground contact points, although this construction is not valid in general). In the general case, we can always [take the ZMP in any plane and construct its support area by polyhedral projection](https://hal.archives-ouvertes.fr/hal-02108589/document).