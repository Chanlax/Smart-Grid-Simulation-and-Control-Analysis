# Smart Grid Renewable Energy Integration and Control System

![MATLAB](https://img.shields.io/badge/MATLAB-Simulation-orange)
![Simulink](https://img.shields.io/badge/Simulink-Power%20Systems-blue)
![Energy](https://img.shields.io/badge/Energy-Renewable-green)

---

# Table of Contents

1. Project Overview  
2. Objectives  
3. System Architecture  
4. Simulation Environment  
5. Mathematical Modeling  
6. Control Strategy  
7. Simulation Results and Analysis  
8. Results Summary  
9. Project Structure  
10. How to Run the Project  
11. Future Improvements  
12. Conclusion  

---

# Project Overview

The rapid growth of renewable energy technologies has created the need for advanced power systems capable of integrating distributed energy resources. Smart grids provide an intelligent infrastructure that enables efficient integration of renewable energy sources while maintaining stability and reliability of the power system.

This project presents the **modeling, simulation, and analysis of a renewable-integrated smart grid system using MATLAB/Simulink**. The system integrates photovoltaic (PV) generation and wind energy conversion with a grid-connected load through power electronic converters and control systems.

The objective of the project is to analyze how renewable energy sources interact with the electrical grid and to evaluate system performance using parameters such as voltage stability, current response, power flow, and generator dynamics.

The developed simulation model demonstrates how renewable sources can operate in coordination with the main grid while maintaining stable power delivery and acceptable electrical performance.

---

# Objectives

The main objectives of this project include:

• To develop a smart grid simulation model integrating renewable energy sources.  
• To simulate photovoltaic power generation in a grid-connected system.  
• To model wind energy conversion and generator dynamics.  
• To evaluate system performance under dynamic operating conditions.  
• To analyze voltage stability, current behavior, and power flow.  
• To study rotor dynamics of the wind generator.  
• To observe system stability when renewable energy sources interact with the grid.

---

# System Architecture

The smart grid model consists of several interconnected subsystems including renewable energy sources, power electronic converters, control systems, and load components.

The main components of the system are described below.

## Photovoltaic (PV) System

The photovoltaic array converts solar irradiance into electrical energy through semiconductor photovoltaic cells. The output of the PV array is DC voltage which is processed using power electronic converters before being delivered to the grid.

The PV subsystem includes:

• PV array model  
• Solar irradiance input  
• DC output voltage generation  

The PV system provides renewable power to the smart grid.

---

## Wind Energy Conversion System

The wind energy conversion system converts wind kinetic energy into electrical power.

The system consists of:

• Wind turbine  
• Mechanical shaft system  
• Electrical generator  
• Rotor dynamics model  

The wind turbine captures energy from wind and transfers it to the generator through the mechanical shaft.

---

## Power Electronic Converter

Power electronic converters play an important role in integrating renewable sources into the grid.

The converter performs the following functions:

• DC to AC conversion  
• Voltage regulation  
• Power flow control  
• Grid synchronization  

These converters ensure that renewable energy sources operate safely with the electrical grid.

---

## Control System

The control system regulates the operation of the power electronic converters and ensures stable system performance.

The controller maintains:

• Stable voltage levels  
• Balanced power flow  
• Grid synchronization  
• Smooth power transfer

Proper control strategies are essential for maintaining system stability.

---

## Grid and Load Interface

The electrical grid acts as the primary power infrastructure and provides backup support when renewable generation is insufficient.

The load represents the power demand connected to the system.

Power can flow from:

• Renewable sources to the load  
• Grid to the load  
• Renewable sources to the grid

This bidirectional interaction is a fundamental characteristic of smart grid systems.

---

# Simulation Environment

The simulation model was developed using the following software tools:

MATLAB  
Simulink  
Simscape Power Systems Toolbox

MATLAB provides the computational environment while Simulink enables dynamic modeling of electrical systems. The Simscape Power Systems toolbox allows accurate modeling of electrical components such as generators, converters, and grid elements.

---

# Mathematical Modeling

## PV Array Model

The output current of the PV array is given by the diode equation:

I = Iph − Io [ exp((V + IRs)/nVt) − 1 ]

Where

Iph = Photocurrent  
Io = Diode saturation current  
Rs = Series resistance  
Vt = Thermal voltage  

This equation models the electrical behavior of photovoltaic cells.

---

## Wind Turbine Model

The mechanical power captured from wind is given by:

P = 0.5 × ρ × A × Cp × V³

Where

ρ = Air density  
A = Rotor swept area  
Cp = Power coefficient  
V = Wind velocity  

This equation represents the power extracted from wind energy.

---

## Rotor Dynamics

The rotor dynamics of the wind generator are governed by the equation:

J (dω/dt) = Tm − Te − Bω

Where

J = Moment of inertia  
ω = Rotor angular speed  
Tm = Mechanical torque  
Te = Electrical torque  
B = Friction coefficient  

This equation describes the dynamic response of the generator rotor.

---

# Control Strategy

A control strategy is implemented to regulate voltage and power flow within the smart grid system.

The controller performs the following tasks:

• Maintain stable DC link voltage  
• Synchronize inverter output with grid frequency  
• Control power injection from renewable sources  
• Stabilize voltage and current signals  

The control system ensures reliable and efficient integration of renewable energy sources with the grid.

---

# Simulation Results and Analysis

The simulation results provide insights into the electrical performance of the smart grid system.

---

## Smart Grid System Model

Full Model Diagram:

[View System Model](Results/system_smartgrid.pdf)

The system model illustrates the interconnection of PV generation, wind energy conversion, converters, control systems, and the grid.

---

## Three Phase Voltage and Current

Result File:

[View Three Phase Voltage and Current](Results/3phase_v&I.pdf)

### Observations

• Voltage waveforms are sinusoidal.  
• The three phases are separated by approximately 120 degrees.  
• Current waveforms follow the voltage waveform.

### Interpretation

The balanced three-phase signals confirm correct operation of the inverter and grid synchronization.

---

## RMS Voltage and Current

Result File:

[View RMS Values](Results/rms_values.pdf)

### Observations

• RMS voltage remains within stable limits.  
• RMS current shows minor oscillations.

### Interpretation

Small oscillations occur due to switching behavior of power electronic converters and control dynamics.

---

## Rotor Speed of Wind Generator

Result File:

[View Rotor Speed](Results/rotor_speed.pdf)

### Observations

• Rotor speed initially increases rapidly.  
• An overshoot occurs during startup.  
• The rotor speed stabilizes after the transient period.

### Interpretation

The wind generator achieves steady-state operation quickly, indicating stable mechanical and electrical performance.

---

## PV Array Voltage

Result File:

[View PV Voltage](Results/v_pv_array.pdf)

### Observations

• PV voltage remains stable during most of the simulation.  
• Minor fluctuations occur due to system dynamics.

### Interpretation

The PV system provides stable DC power to the converter.

---

## RMS Power Response

Result File:

[View RMS Power](Results/p_rms.pdf)

### Observations

• Power rises rapidly during startup.  
• After the transient period, power stabilizes.

### Interpretation

The system successfully regulates power flow during operation.

---

## Grid Power Supply

Result File:

[View Power Supply](Results/powersupply.pdf)

### Observations

• Grid power stabilizes quickly.  
• Load receives consistent power.

### Interpretation

The grid provides support when renewable generation fluctuates.

---

# Results Summary

The simulation results demonstrate the following key findings:

• Balanced three-phase voltage and current signals.  
• Stable rotor speed of wind generator.  
• Stable PV voltage output.  
• Controlled power flow between renewable sources and the grid.  
• Acceptable RMS voltage and current fluctuations.

These results confirm that renewable sources can be effectively integrated into smart grid systems.

---

# Project Structure

smart-grid-project

README.md

model  
smartgrid_simulink_model.slx

results  
system_smartgrid.pdf  
3phase_v&I.pdf  
rms_values.pdf  
rotor_speed.pdf  
v_pv_array.pdf  
p_rms.pdf  
powersupply.pdf

---

# How to Run the Project

Step 1: Clone the repository

git clone https://github.com/yourusername/smart-grid-project.git

Step 2: Open MATLAB

Step 3: Open the Simulink model

smartgrid_simulink_model.slx

Step 4: Run the simulation

---

# Future Improvements

Possible future improvements include:

• Integration of battery energy storage systems  
• Implementation of advanced MPPT algorithms  
• Smart load management  
• AI-based energy optimization  
• Fault detection and protection systems  

These enhancements will improve the reliability and efficiency of the smart grid system.

---

# Conclusion

This project demonstrates the successful modeling and simulation of a renewable-integrated smart grid system using MATLAB/Simulink.

The results confirm that photovoltaic and wind energy systems can be effectively integrated with the electrical grid while maintaining stable voltage, balanced power flow, and reliable energy delivery.

The developed model provides a strong foundation for future research in renewable energy integration and smart grid technologies.
