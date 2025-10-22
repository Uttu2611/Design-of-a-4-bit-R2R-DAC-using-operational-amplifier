# Design-of-a-4-bit-R2R-DAC-using-operational-amplifier
Schematic and DC &amp; Transient characteristics.

## Introduction
A Digital-to-Analog Converter (DAC) is a device that converts digital signals into analog signals. The reverse process is done by an Analog-to-Digital Converter (ADC), which converts analog signals into digital form. When converting between digital and analog formats, some quality loss can occur. Therefore, high-quality DACs and ADCs are important for accurate sound and video signal conversion.

# Block Diagram

<img width="502" height="446" alt="DAC" src="https://github.com/user-attachments/assets/f90d0915-24e1-4693-9e8e-055f4c3ad282" />

# R2R DAC Implementation Using Op-AMP

<img width="1453" height="691" alt="R2R_DAC" src="https://github.com/user-attachments/assets/183de42e-d5db-46a7-bd75-71870d6cf9f3" />

An R‑2R ladder converts an N‑bit digital word into an analog voltage (or current) using a repeating network of resistors of values R and 2R. Each ladder node corresponds to one bit; a bit is either tied to a reference voltage (V_ref) when logic 1, or to ground when logic 0 (or switched between V_ref and 0V using transistors). The resulting currents from the ladder are summed by an op‑amp to produce an analog voltage proportional to the binary value.

**Inverting Summing Op‑Amp Interface (common)**

A frequently used interface is an inverting summing op‑amp. With proper reference and scaling, the ideal output voltage is:

**𝑉𝑜𝑢𝑡 = −𝑉𝑟𝑒𝑓×(𝐷/2^𝑁)**

**Where:** D is the unsigned integer value of the N‑bit digital input (0..2^N-1)
           𝑉𝑟𝑒𝑓 is the voltage applied to each 1 bit (commonly Vcc or a stable reference)

The negative sign comes from the inverting configuration. Use a second inverting stage or a rail‑to‑rail op‑amp in non‑inverting arrangement to obtain a positive output if needed.






# Referance
https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.electronicsengineering.nbcafe.in%2Fr-2r-ladder-da-converter%2F&psig=AOvVaw1Hmi18PkmWpfk7TI_a4LDZ&ust=1761218011991000&source=images&cd=vfe&opi=89978449&ved=0CBgQjhxqFwoTCOjImsbWt5ADFQAAAAAdAAAAABAE
