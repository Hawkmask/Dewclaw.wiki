# Current Goals
This section contains my personal goals for the project.Each overarching goal is a big header. the specifics are below in hierarchal bullet points. They aim to answer the below questions.
1. What is the ideal place to gather a signal from?
2. Is it possible to clean the signal enough and have enough muscle control to finely position a control signal?
3. How does the brain react when using the extra thumb?
4. Is it possible to trick the brain into "feeling" a limb it doesn't actually have?

## Use EMG to control thumb.
* Get EMG signal from user.
    * Make EMG sensor or acquire one.
        1. Build an EMG circuit. Hopefully not 100% from scratch (aka, DIY In-Amp). I have a AD8225ARZ. We'll see if it works.
            * If all else fails, the EXG Pill looks useable and provides open source code.
        2. Acquire EMG leads.
    * Make a filter for all the random noise of other nerves and the 60Hz surrounding signals.
    * Locate 2 controllable muscles for each DoF.
        * This may or may not be on the forearm. Other options are the ear muscles, or intercostal.
* Process raw EMG signal into something useful.
    * Maybe relies on magnitude of the impulse at contraction and relaxation. Open-source code for this already exists on other EMG hardware.
* Revamp control algorithm for use with signals from nerve impulses.
    * Should be similar to using a flex sensor after processing the signal.
    * Maybe add some calibration setting to set limits corresponding to the maxes of the user's muscle signal.

## Provide feedback to the user.

