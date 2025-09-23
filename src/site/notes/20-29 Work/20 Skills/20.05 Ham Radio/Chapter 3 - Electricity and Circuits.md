---
{"dg-publish":true,"permalink":"/20-29-work/20-skills/20-05-ham-radio/chapter-3-electricity-and-circuits/","created":"2023-12-29T12:28:12.221+08:00","updated":"2025-09-23T23:09:24.005+08:00"}
---

I think you already know this, Voltage is the emf/potential difference, Current is the flow of electrons. You measure voltage using a voltmeter and expresses in volts, measure current using an ammeter and expresses in amps. Direct current will only flow in one direction or no current, while alternating current will regularly "reverse current". 

Remember that radio signals inside a cable or wire is AC!

Don't forget about series and parallel circuits. 
## Multimeter usage

You do not want to damage your multimeter so here are some tips:
- Using the ohms mode on a live circuit
- Be careful of the voltage rating on your multimeter and the probes/leads, using it beyond the rating will cause a "flashover" and could shock you

Some other tips from laojiaos in the ham radio industry:
- If you are in ohms mode and the reading keeps increasing, you might be measuring a large value capacitor (your DMM is charging the capacitor)

## Ohm's Law and Power

![Pasted image 20231229124241.png](/img/user/assets/Pasted%20image%2020231229124241.png)

You should know this by now...

Power is the rate of electrical energy being used (in our context). The **load** is the device that consumes/dissipates power. 


## RLC

This one you should know....

## Reactance / Impedance

Under pure resistive loads, AC voltages would be in phase. 

Capacitors cause a current **lead** w.r.t the voltage. Remember that since capacitors smooth the voltage, it works against changes in voltage.

Inductors cause a current **lag** w.r.t the voltage. Remember that inductors resist change in current due to its magnetic field.

The result of this opposition to AC current flow is called **reactance**, measured in **ohms** and has the symbol $X$. There is capacitive and inductive reactance, and the amount of reactance depends on 2 things:
1. The value of the cap/inductor
2. The frequency of the AC current

A combination of reactance and regular R resistance is called **impedance** also measured in ohms. This is a key concept in RF, and because all real world systems have reactance and resistance, impedance is often used.

## Resonance

In an LC circuit that has both capacitive and inductive reactance, both reactances might happen to be the exact same and cancel each other out, causing a condition called **resonance**. Frequency of said resonance is therefore called the **resonant frequency**.


A "**tuned/resonant circuit**" requires both a capacitor and inductor to function. Given a variable capacitor and inductor, you can tune this resonant frequency.
Why tune a circuit? Because this circuit will act as a filter that passes/blocks signals at its resonant frequency. In general, a tuned circuit can do 3 things:
1. Generate a signal
2. Band pass filter
3. Band stop filter

## Semiconductors

Quick recall: the striped end of a diode is the cathode. 

Transistors can amplify or switch electrical power. Using a small signal to control/amplify a larger signal is called **gain**.

Usually we would see 2 types of transistors, BJTs and FETs. RF power transistors are the primary gain-producing component in RF power amps (and they can either BJT or FET as well!).

## Circuit Protection

Fuses and circuit breakers break the circuit when excessive current passes through the circuit. You must replace a protection device with an identically rated one suitable for the circuit, or else a higher amperage rated protection device wouldn't trip when the circuit is already on fire.

There's also special cases of surge protectors which limits temporary voltage transients by dissipating the energy as heat. Lightning arrestors on the other hand does a similar job but within an antenna feed line and can handle much higher voltages/currents of a lightning strike.


## Switches and Relays

A brief reminder about throw vs pole: Pole represents the number of "levers" the switch has (and also how many inputs the switch has), and throws represents the number of positions possible on the output side.


## Diagrams/Schematics

**Schematics** is the standard way for us to exchange information regarding complex circuits. 

There are different types of grounds, so we should be careful which one we use:
![Pasted image 20231229131323.png](/img/user/assets/Pasted%20image%2020231229131323.png)

- Chassis ground is only connected to the external chassis of the device. This external chassis might not be connected to Earth
- Common ground is simply tying all the signals together
- Analog or Digital Common ground is used to protect the analog side from noise created on the digital side

![Pasted image 20231229131532.png](/img/user/assets/Pasted%20image%2020231229131532.png)

## Radio Circuits

Here's where we learn actual radio stuff :D

These will create circuit blocks known as **stages** that links together to form radio systems.

### Oscillators and Amplifiers

Oscillators simply create a signal at one frequency, and this frequency determines the receivers'/transmitters' input/output frequency. 

This oscillating single frequency signal is then modulated with the data we want and fed into an amplifier, which then feeds into an antenna. 

**Quick note**: the oscillator's signal out is very very weak, and cannot be directly modulated. It has to be amplified once with a smaller amplifier called a **driver**. 

![Pasted image 20231229135120.png](/img/user/assets/Pasted%20image%2020231229135120.png)

In the figure above we see a very simple morse code transmitter.
### Modulator

A modulator combines a data signal with an RF signal. The demodulator does the opposite by turning an RF signal back into data.
### Mixer

Mixers combine 2 RF signals and shift one of them to a third frequency. They have special applications that will be discussed later.






