**Servo Jitter**
- Underpowered
  - Too low of voltage or current, especially when it comes to the Savox motors, causes a lot of jitter
- Resonant power circuit/ too much fluctuation on the power rail
  - Add a decoupling capacitor and resistor between ground and the power line; this should cut some of the noise
- Incorrect servo PWM frequency
  - Check servo documentation to ensure the frequency of PWM is correct. Incorrect frequency can lead to unpredictable behavior

**Noisy Signal**
- Resonant power circuit/ too much fluctuation on the power rail
  - Add a decoupling capacitor and resistor between ground and the power line; this should cut some of the noise
- Bad power supply
  - Unfortunately, a laptop battery is unstable enough to power the Dewclaw. This is still something being fixed. Until then, the best bet is a high-quality desktop power supply.
