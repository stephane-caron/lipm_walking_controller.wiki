You will notice in the default configuration of the controller that CoM admittance control (ZMPCC) is disabled. The motivation for this is that ZMPCC has both upsides and downsides, and we leave it to the user to enable it on a case by case basis. In what follows, we discuss these pros and cons in the context where ZMPCC is used *in parallel* with the two other force control laws of LIPM stabilization (ankle- and leg-based admittance).

### Pro: it helps balance under ZMP saturation

Historically, CoM admittance control has helped us (1) improve sagittal sway on HRP-4 while stair climbing (_e.g._ in [this experiment](https://www.youtube.com/watch?v=vFCFKAunsYM)) and (2) improve lateral stepping with 0.7/0.1 phase durations. ZMPCC mostly helps when the ZMP saturates its support area (see [Fig. 3 of the manuscript](https://hal.archives-ouvertes.fr/hal-01875387/document)). It can then be used for disturbance rejection, in particular if your walking controller does not have automatic stepping (like the present version of this controller!).

Note that, if your robot saturates ZMP constraints during nominal walking, then I would recommend you focus on improving your walking pattern rather than increasing CoM admittances.

### Con: it picks up vibrations

A big issue with ZMPCC is that it is more prone than the two other laws to pick up vibrations, especially on robots with rigid ankle flexibilities like HRP-4. This issue also appears in the [VHIP stabilizer](https://github.com/stephane-caron/vhip_walking_controller), which implements an extension of ZMPCC, and is documented in [Section V.A of this paper](https://hal.archives-ouvertes.fr/hal-02289919/document). One solution to get past these vibrations is to add a proper (not low-pass) signal filter, as done in [TORO's inverse-dynamics controller](https://doi.org/10.1109/ICRA.2018.8462862).