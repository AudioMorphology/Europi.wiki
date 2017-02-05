Europi uses a number of pre-calculated slew profiles, which are applied to CV Voltage transitions according to the setting appropriate to each step.

The main types are linear and exponential, and initially both forward and reverse exponential curves have been calculated as follows:

[[https://github.com/AudioMorphology/Europi/blob/master/resources/images/slew_profiles.png|alt=Slew Profiles]]

An exponential curve represents the voltage over time for both charging and discharging a capacitor via a resistor, so are a close approximation to an analogue slew limiter, the curve is given by the following general equation:

[[https://github.com/AudioMorphology/Europi/blob/master/resources/images/exponential_equation.png|alt=Exponential Equation]]

Where: 
* Vc is the voltage across the capacitor
* Vs is the supply voltage
* t is elapsed time
* RC is the time constant of the Resistor-Capacitor charging circuit
* e is the number whose natural log is = 1 (approx 2.71828)


