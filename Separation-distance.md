Distances between sources and detectors involved in the same channels can be used to:
- evaluate a montage while planning an experiment
- filter channels where separation is too long or too close
- inform MBLL

# Main process

This process is available in NIRS > compute separations. It takes NIRS data as input and compute all channels separations based on the channel definition. It takes no additional parameters.

The output is a map of separation distances in millimeters.

TODO: add snapshot on finger tapping.

# Compute function

The core function can be called via:
```matlab
separations = process_compute_separations('Compute', ChannelDef);
```
where:
   * `ChannelDef` is the channel definition as loaded by brainstorm (cf `db_template('')`)
   * `separations` is a **column** vector (nb_channels x 1)

 