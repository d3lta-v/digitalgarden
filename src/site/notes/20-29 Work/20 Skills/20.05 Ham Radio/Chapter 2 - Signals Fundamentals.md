---
{"dg-publish":true,"permalink":"/20-29-work/20-skills/20-05-ham-radio/chapter-2-signals-fundamentals/","created":"2023-12-28T21:55:58.065+08:00","updated":"2025-09-23T23:09:17.865+08:00"}
---

Be familiar with SI prefixes. This should be fairly straightforward

![Pasted image 20231228215745.png](/img/user/assets/Pasted%20image%2020231228215745.png)

## Frequency and Phase

We know that radio waves have amplitude and frequency, and associated with frequency is period. 

More importantly, **harmonics** are signals that has a frequency that's a multiple of the **fundamental frequency**. A "second harmonic" refers to a wave that has 2 times the frequency of the fundamental frequency.

![Pasted image 20231228220541.png](/img/user/assets/Pasted%20image%2020231228220541.png)

The position within a cycle is called a phase. 
## Radio Spectrum

![Pasted image 20231228221015.png](/img/user/assets/Pasted%20image%2020231228221015.png)

This diagram is a common representation of the radio frequency spectrum. A specific range of frequencies for a certain purpose is called a **band**. 

![Pasted image 20231228221301.png](/img/user/assets/Pasted%20image%2020231228221301.png)

When scrolling through a waterfall diagram, you will see a pattern similar the diagram above. A receiver can only retrieve information from one signal at a time. 

The formula for converting frequency to wavelength is $\lambda = v / f$. 

Light speed is usually defined as 300 million m/s. 

In ham radio terminology, it's common to refer to frequency bands with their wavelength instead. Common bands include: 
- VHF
	- 2 meter: 144MHz
	- 1.25 meter: 220MHz
- UHF
	- 70cm: 420MHz
	- 33cm: 928MHz


## Radio Equipment

### Transceiver

A transceiver is exactly what it says, a transmitter and receiver built into one system. 

- Transmitters are called XMTRs
- Receivers are called RCVRs
- **Transceivers** are called XCVRs or "rigs"

![Pasted image 20231229122450.png](/img/user/assets/Pasted%20image%2020231229122450.png)

Within this system there's a TR switch that changes the mode from transmit to receive and back again. The antenna turns radio signals from a transmitter into energy, and captures radio waves to turn them into signals for the receiver. The lines connecting the antenna with the transmitter/receiver is called a **feed line**. 

### Repeaters

Repeaters as the name implies, re-transmits a received signal simultaneously on another channel/frequency. This is called duplex communication because transmit and receive happens at the same time. 

![Pasted image 20231229122714.png](/img/user/assets/Pasted%20image%2020231229122714.png)

Notably, instead of a TR switch (half duplex), you can only transmit or receive at one point in time, not both at the same time.
