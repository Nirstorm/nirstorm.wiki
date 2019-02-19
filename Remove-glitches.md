# Context

Transient deconnections or sampling error may happen during recording. Here, the case of very brief glitches happening only during one sample is considered.

The signal of such artifacts looks like spikes with large variations:

![signal](https://raw.githubusercontent.com/wiki/Nirstorm/nirstorm/images/nirs_manual_deglitch_signal_example1.png)

![signal zoom](https://raw.githubusercontent.com/wiki/Nirstorm/nirstorm/images/nirs_manual_deglitch_signal_example_zoom.png)

# Process

The process `NIRS > Remove glitches` works by detecting hat-shape patterns with large variations in the signal.
It then replaces the detected artifactual samples with the mean of the two flanking samples.

![signal zoom](https://raw.githubusercontent.com/wiki/Nirstorm/nirstorm/images/nirs_manual_deglitch_process_panel.png)

Large variations are defined by X times the standard deviation of the gradient, where X is set by the user.
 
# Example

![signal zoom](https://raw.githubusercontent.com/wiki/Nirstorm/nirstorm/images/nirs_manual_deglitch_input_full.png)

![signal zoom](https://raw.githubusercontent.com/wiki/Nirstorm/nirstorm/images/nirs_manual_deglitch_result.png)
