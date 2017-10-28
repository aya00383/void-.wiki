Designs in HFSS yield a tons of useful information; however, wrong designs may spit out wrong data. It's very important to stay tuned and not to make mistake while designing. In this page, tips over the two excitation source modes will be briefly covered. The two excitation modes are (1) lumped port (2) wave port

***

# 1. Lumped port
   * Lumped ports for excitation source are usually used when you know about the characteristic impedance of the structure. Thus, lumped port excitation sources are useful to simple transmission line where the characteristic impedance is usually known. 

# 2. Wave port
   * You don't have to know about the characteristic impedance of the structure ahead of time; therefore, it's useful when the characteristic impedance is not a known parameter. However, the radiation box (the vacuum box) must be designed such that the wave port sections are not in the radiation box. Usually, the vacuum box is designed to touch the wave port section which renders the wave ports override the radiation boundary. 

   * If you designed your radiation box such that the wave port sections are inside the box, then you might get an error message something like "Port is assigned to an internal face."