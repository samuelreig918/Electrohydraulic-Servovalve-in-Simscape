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

Based on the Moog761 document, we can get the maximum orifice area with the equation of Area = flow rate / Discharge * sqrt(2 * pressure * density of ISO VG32 (Mobil univis N 32) of 876 kg/m³) which was around 5.46mm^2, rounded to 5.5mm^2.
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
- Spool travel between closed and open orif...: 0.005 m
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
I got the same 19L/min reading from the pressure source and the orifices. 
Sine block with 1 amplitude
I got the orifices A and B to take turns. 