You will notice in the default configuration of the controller CoM admittance control is disabled.

Note that we commonly abbreviate CoM admittance control as "ZMPCC" as it is the original acronym used by Nagasaka-san when he introduced it (then called "ZMP compliance control").

### Pros and cons

The following comments apply in the context of LIPM stabilization, where we also have ankle- and leg-based admittance control. We are discussing the effect of ZMPCC *in parallel* with these two other force control laws, not the pros and cons of ZMPCC in itself.

Historically, CoM admittance control has helped us (1) improve sagittal sway on HRP-4 while stair climbing ([September 2018 experiment](https://www.youtube.com/watch?v=vFCFKAunsYM)) and (2) improve lateral stepping with 0.7/0.1 phase durations. In my opinion (@stephane-caron), ZMPCC mostly helps when the ZMP saturates its support area (see [Fig. 3 of the manuscript](https://hal.archives-ouvertes.fr/hal-01875387/document)). It can then be used for disturbance rejection, in particular if you don't automatic stepping like in the present version of this controller. However, if you saturate ZMP constraints during nominal walking, then I would recommend you focus on improving your walking pattern rather than increasing CoM admittances.

The problem with ZMPCC is that it is more prone than the two other laws to pick up vibrations, especially on robots with rigid ankle flexibilities like HRP-4. This issue also appears in the [VHIP stabilizer](https://github.com/stephane-caron/vhip_walking_controller), which implements an extension of ZMPCC, and is documented in [Section V.A of this paper](https://hal.archives-ouvertes.fr/hal-02289919/document). One solution to get past these vibrations is to add a proper (not low-pass) signal filter, as done in [TORO's inverse-dynamics controller](https://doi.org/10.1109/ICRA.2018.8462862).