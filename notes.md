First entry 1:04pm:

My teacher said to go block by block, testing them, and learn how they behave, also to start with the finals blocks and work my way to the beginning.

I am basing my modeling from the Moog761 series documentation.
I am also using the Challenges in modelling and simulating hydraulic servovalve by JOERG EDLER & SAMO GOLJAT  article because they did they modeled the same valve in Simulink and Simscape. 

This is going to be a simple modeling that doesn't considering many things like Hysteresis, threshold, temperature effects and the flapper-nozzle first stage. 

I used the ISO VG32 (Mobil univis N 32) at 313.15K, since the oil, according to the https://www.mobil.eu/en-gb/lubricants/products/products/univis-n-32 , has a 32mm^2/s at 40°C same as the oil tested in the Moog761 documentation, and it is the same oil that the JOERG EDLER article used for theirs, and it gave them comparable results that appear in the Moog761 documentation.  
I first tried out the 4 way - 3 Position directional valve to learn how it behaves and check that the same pressure of 35bars is corresponding to 19L/min of the documentation of the Moog761.
I placed a constant signal of 0.0075m, which is equivalent to the P to A orifice, making the valve open fully. 
Placing a constant pressure source of 35 bar to check that the system behaves the same as in the documentation.
Placed a volumetric flow rate sensor out of the pressure source to detect if liquid is flowing and if at 19L/min.
I am multiplying the volumetric flow sensor value by 60000 to convert the m^3/s to L/min.

Based on the Moog761 document, we can get the maximum orifice area with the equation of Area = flow rate / (Discharge * sqrt(2 * pressure / density of ISO VG32 (Mobil univis N 32) of 876 kg/m³)) which was around 5.54mm^2, rounded to 5.5mm^2.
The spool travel distance I left it with 7.5mm, so that as soon as it starts moving it already starts letting liquid pass.
Everyrhing from in the valve parameters from leakage down to smoothing factor, I left predetermined, since the goal is to simplify the model.As well as the entrained air.

For the constant signal value that indicates in which direction the valve should move, it has to be at least the same amount to what the Orifices P to A and etc are assigned, or else it won't allow the maximum flow.

To understand when the Directional valve is changes from P to A and P to B and etc, I added a ps Sine signal to switch from modes.
This allowed me to visualize when liquid flows from P to A, and P to B. 
I am not using T to A and T to B, since it isn't necesseray to comprehend when the switching happens.


==================================================
PRESSURE SOURCE (IL)
==================================================
[Parameters]
- Source type: Constant
- Pressure differential: 35 bar


==================================================
RESERVOIR (IL)
==================================================
[Parameters]
- Reservoir type: Constant
- Reservoir pressure specification: Atmospheric pressure

==================================================
ISOTHERMAL LIQUID PREDEFINED PROPERTIES (IL)
==================================================
[Liquid]
- Isothermal liquid: ISO VG 32 (Mobil UNIVIS N 32)
- System temperature: 313.15 K
- Viscosity derating factor: 1
  - Configurability: Compile-time
- Atmospheric pressure: 0.101325 MPa
- Pressure below minimum valid value: Error

Notes: Entrained Air collapsed.


==================================================
4-WAY 3-POSITION DIRECTIONAL VALVE (IL) [Set 2]
==================================================
[Valve Configuration]
- Positive spool position open connections: P-A, B-T
- Neutral spool position open connections: All closed
- Negative spool position open connections: P-B, A-T
- Consistency check for neutral spool position...: Warning

[Model Parameterization]
- Area characteristics: Identical for all flow paths
- Orifice parameterization: Linear - Area vs. spool travel
- Spool travel between closed and open orif...: 0.0075 m
- Maximum orifice area: 5.5 mm^2
- Leakage area: 1e-10 m^2
- Cross-sectional area at ports P, T, A and B: inf m^2
- Discharge coefficient: 0.64
- Critical Reynolds number: 150
- Smoothing factor: 0.1
- Pressure recovery: Unchecked

[P-A Orifice]
- Spool position at maximum P-A orifice area: 7.5e-3 m

[P-B Orifice]
- Spool position at maximum P-B orifice area: 7.5e-3 m

[A-T Orifice]
- Spool position at maximum A-T orifice area: 7.5e-3 m

[B-T Orifice]
- Spool position at maximum B-T orifice area: 7.5e-3 m

==================================================
PS CONSTANT
==================================================
[Parameters]
- Constant: 0.0075 m

==================================================
PS SINE WAVE
==================================================
[Parameters]
- Amplitude: 1 1
- Bias: 0 1
- Frequency specification: Frequency (SI)
- Frequency (SI): 1 Hz
- Phase: 0 rad

Results: 
Constant block with 0.0075m
I got 19.1L/min reading from the pressure source and the orifices. 
Sine block with 1 amplitude
I got the orifices A and B to take turns. 


Entry 2 8:53pm

The responses of the flow rate was instant, which isn't real. 
I added a transfer function at the input of the S of the valve, with the intention of it affecting the flow rate of the outputs.
Basing myself on the doc of the Moog761, I can an approximate of the transfer function of the servo valve by looking at the Bode diagrams.
The diagrams were "Measured with 40 % signal amplitude, at 3,000 psi (210 bar) pilot or operating pressure, fluid viscosity of 24 cSt, and fluid temperature of 104 °F (40 °C)".
As a limitation, I tested the transfer function with 35 bar and 32cSt.
I based myself on the H19JOGM4VPL that at 140Hz it has -3dB, 90 deg phase lag at 230Hz and a step response of 3ms.
I assume the transfer function isn't of first order because they never reach 90° phase lag.
I assume it is of second order, due to the manufacturers indicating the frecuency that causes the 90 deg phase lag, which is important for second order functions, because it indicates the natural frequency of the transfer function.
By doing some back tracking, I got the transfer function.
The equation: Magnitude = 20 log10(Magnitude of tf) can be used to get the "Magnitude of tf" if we already have the magnitude, which is -3dB.
-3 = 20 log(Magnitude of tf) => -3 / 20 = log10(Magnitude of tf) => 10^(-3 / 20) = Magnitude of tf => 0.707 = Magnitude of tf
Then using the equation Magnitude of tf = 1 / sqrt((1 - w^2/wn^2)^2 + (2xiw/wn)^2), we isolate xi
We already have wn: assuming that the 90 phase lag indicates the wn, so 230Hz*2*pi = 1445.132 => 1445 rad/s aprox
We already have w, because for the Magnitude of tf we have the frequency of 140Hz. 
(I am not going to write the steps to isolate the value of xi, Perplexity will show the equations in the report).
Finally we have a value of 1.04 for xi. 
With that the transfer function that represents the servo valve system is 2088406 / (s^2 + 3005s + 2088406).
Right now the transfer function takes in meters, and outputs meters, it still doesn't have the conversion from current to meters.

I tested the transfer function with a step, and it does have a response time of 3ms at 91% of the gain. 
I also tested it in the valve, with a step of 0.0075, to represent the command to fully open the valve, and it also reached the 91% of 19.1L/min in at 3ms.
This transfer function represents the current-to-spool-position dynamics, but I will use this transfer function to help represent the flapper-nozzle system that will actuate the valve.

Entry 3: 12:21am

Passed the transfer function that represents the current-to-spool-position dynamics into a physical model of a mass-spring-damper system.
The reason to represent it with a mass-spring-damper is because the current received applies a force onto the whole system which has a mass represented by the individual masses of the spool, armature, and flapper-nozzle, which makes it to physicaly move them, which in turn also tells the spool how much to move.
The input is a current which applies a force, and the output is the position moved for the spool.
We use the same natural frequency and damping ratio for the mass-spring-damper 


A mass-spring-damper is represented with the following ft: (1/m)/(s^2 + (b/m)* s + k/m)
I assigned a certain mass to represent all the mass of the needed to be move with 10grams, since the components to be moved are really small, so I assume a small weight.
With 0.01kg in mind, we find k with k/m = 2088406 => k = 20884.06 N/m.
With 0.01kg in mind, we find c with c/m = 3005 => c = 30.05 Ns/m.
Finally, I fix the input unit conversion. 
A step of 1N was divided by 20884.06 due to when at steady state time tends to infinity, s = 0, so we have (1/m)/(k/m) which gives 1/k => 1N/20884.06N/m => 47.9microm.
So the input is multiplied by a gain of 20884.06 to make the input and output 1 to 1 ratio.

The mass-spring-damper system gives the same output with the same input. 

Entry 4: 1:49am

Now I integrate the electrical system. 
The servo valves are supplied current, which passes trough it's coils around the armature, and in turn makes the flapper-nozzle move.
That means I have to supply this said current to the servo valve.
Eventhough the valve has two coils I only model one 

Checking the specifications for the H19JOGM4VPL, it is a single coil that requires 40mA, has 80 Ohm coil resistance, and it has a 0.22H inductance.
This means I need a single inductor with a resistance in series to represent the coil resistance.
To get the 40mA needed, I need to supply a certain amount of voltage to the circuit.

When doing the transfer function of the RL circuit, we get (1/R) / ((L/R)s + 1).

==================================================
INDUCTOR
==================================================
[Main]
- Inductance: 0.22 H
- Tolerance application: None - use nominal value
- Series resistance: 0 Ohm
- Parallel conductance: 1e-9 1/Ohm

Operating Limits, Initial Targets, Nominal Values, and Faults predetermined.


==================================================
RESISTOR
==================================================
[Parameters]
- Resistance: 80 Ohm

Initial Targets and Nominal Values predetermined

The 40 mA, 80 Ω and 0.22 H come from the L coil row of the catalog's coil table (page 13).
The series resistance of 0 is intentional because the resistance is represented as separate block. 


A step of 1V was divided by 80 due to at steady state time tends to infinity, s = 0, so we have (1/R) which gives 1/R => 1V/80Ohm => 0.0125A.
So to get the 40mA, we do 40mA = V/80Ohm => 3.2V.
The input needed to reach the 40mA is 3.2V. 

When testing, it did give 40mA when a 3.2V was supplied. It reached 40mA in roughly 12ms, meaning it is way slower than the step response of the valve of aproximately 99% of 5ms.
It is normal that the time of the whole system would increase to reach the 0.0075m displacement for the spool, since we are driving the coils by voltage, not by current.

Now, I created the transfer function of the electrical system, and connected it behind the transfer function of the valve. 

==================================================
TRANSFER FCN (First / Electrical System)
==================================================
- Numerator coefficients: [0.0125]
- Denominator coefficients: [0.00275 1]
- Parameter tunability: Auto
- Absolute tolerance: auto
- State Name: ''


==================================================
TRANSFER FCN ("Transfer function of servo valve")
==================================================
- Numerator coefficients: [2088406]
- Denominator coefficients: [1 3005 2088406]
- Parameter tunability: Auto
- Absolute tolerance: auto
- State Name: ''

The step input would be of 3.2, to represent the voltage.
A gain was placed in between the transfer functions in order to convert the mA to m. 
I made a conversion of 0.0075/0.04 = 0.1875 to get 40mA to 0.0075mm.

I also connected the RL circuit to the mass-spring-damper system, adding the 0.1875 gain, making the total conversion from the electrical circuit to the mechanical circuit of 0.187 * 20884.06 = 3916 N/A

We can observe that the responses of the transfer functions and their models are the same. 


 
Entry 5: 3:33am 

I connected the RL circuit to the mass-spring-damper system, and it worked.
As a converter from electrical-to-mechanical I used a current sensor, and converted it's A unit to N with the 0.1875 and 20884.06 gains.
When supplied 3.2V positive voltage, 19L/min was seen in the Orifice A, and none in Orifice B
When supplied -3.2V negative voltage, 19L/min was seen in the Orifice B, and none in Orifice A.
When supplied a 3.2V sine voltage of 1Hz, both orifices take turns to reach 19L/min, like in the first examples.


Entry 6: 4:16am

When supplied 0V, 0L/min was seen in the Orifice A and B
Added the Bode Plot, with input of 1.6V so that the system doesn't start at 0, and snapshot times at 0.2 for the same reason. 
We can observe that the system amplifies by 16dB frequencies up to 200 rad/s before it starts reducing the signals.
It reaches to -270, meaning it is a third order transfer function.
It reaches 135° phase lag at 1000 rad/s.
It reaches -3dB at approximately 1050 rad/s. 



Entry 7: 5:02am

Added the double acting actuator with a mass and a damper to it.
I only considered the damper, because a spring would imply that the load has an elastic element making a force based on the displacement.
I based my piston's parameters on the parameters used on the Research on High-Precision Position Control of Valve-Controlled Cylinders Based on Variable Structure Control by Bingwei Gao * , Wei Zhang, Lintao Zheng and Hongjian Zhao.
Mass of 25kg, piston stroke of 0.1m, piston's areas of 0.001m^2, and damper of 4000Ns/m.

At 3.2V, it takes close to 4.5 seconds for the piston to reach it's full stroke. 
The flow rate of Orifice A shoots up to 19L/min, but then lowers immediately to around 14L/min because the 35bar gets splitted for P-A and B-T.
This is shown by flow rate = Area * Discharge * sqrt(2 * 35/2 / density of ISO VG32 (Mobil univis N 32) of 876 kg/m³) = 13.4L/min aprox.
I elevate the pressure to 70 bar, in hopes of having 35 bar in each orifice, but they sit at 30bar aproximately.
The piston rapidness elevates, and it reaches 0.1m stroke at less than 0.5s.
Orifice A and B mirror between themselves the flow rates.

At -3.2V, the flow doesn't have anywhere to go, because the piston is already retracted. So we just observe the initial spike of flow rate and piston stroke

I added a Pulse generator, of 3.2V and we can observe the piston's stroke augment with each pulse.
The flow rates turn on and off very quickly.

I finally combined the first pulse generator with a -3.2V, and we can see how the piston extends and retracts itself back to 0m.


| Omitted                  | What it is                                                                                                                                                                                               | Why left out                       |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| Hysteresis, threshold    | Response depends on the direction of approach, and tiny commands don't move the spool. The catalog lists typical values of 3.0 and 0.5 Moog-ServoValves-761Series-Catalog-en.pdf (units lost in my copy) | Small, and needs a nonlinear model |
| Temperature              | Oil viscosity and coil resistance change with temperature                                                                                                                                                | Held at 40 °C                      |
| Flapper-nozzle stage     | The first hydraulic stage that moves the spool                                                                                                                                                           | Lumped into the mass-spring-damper |
| Back-EMF                 | Motion induces voltage in the coil                                                                                                                                                                       | Partly in the apparent inductance  |
| Leakage                  | Small flow past the spool at neutral                                                                                                                                                                     | Set to a negligible value          |
| Load spring and feedback | An elastic load and position control                                                                                                                                                                     | Not part of the assignment         |

==================================================
PULSE GENERATOR
==================================================
[Parameters]
- Pulse type: Time based
- Time (t): Use simulation time
- Amplitude: 3.2
- Period (secs): 4
- Pulse Width (% of period): 2.5
- Phase delay (secs): 5
- Interpret vector parameters as 1-D: Checked
```[cite: 13]


==================================================
PULSE GENERATOR (Pulse Generator1)
==================================================
[Parameters]
- Pulse type: Time based
- Time (t): Use simulation time
- Amplitude: -3.2
- Period (secs): 4
- Pulse Width (% of period): 2.5
- Phase delay (secs): 2.5
- Interpret vector parameters as 1-D: Checked



==================================================
TRANSLATIONAL DAMPER (Translational Damper2)
==================================================
[Main]
- Damping coefficient: 4000 N*s/m

Notas: Thermal Port y Faults contraídos.


==================================================
MASS (Mass2)
==================================================
[Parameters]
- Mass: 25 kg
- Number of graphical ports: 1

Notas: Initial Targets y Nominal Values contraídos.


==================================================
DOUBLE-ACTING ACTUATOR (IL)
==================================================
[Actuator]
- Same fluid on both sides: Marcado
- Mechanical orientation: Pressure at A causes positive displacement of R relative to C
- Piston cross-sectional area in chamber A: 0.001 m^2
- Piston cross-sectional area in chamber B: 0.001 m^2
- Piston stroke: 0.1 m
- Dead volume in chamber A: 1e-5 m^3
- Dead volume in chamber B: 1e-5 m^3
- Environment pressure specification: Atmospheric pressure



