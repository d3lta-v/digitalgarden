---
{"dg-publish":true,"permalink":"/20-29-work/20-skills/20-05-ham-radio/chapter-5-radio-equipment/","created":"2024-04-29T14:47:59.104+08:00","updated":"2025-09-23T23:10:00.118+08:00"}
---

We previously looked at basic equipment and theory. Now we can start actually talking about transmitting information!

## Modulation

Modulation puts communication into radio waves. 

Bandwidth is the range of the signal's spread. E.g. the human voice is from 300Hz to 3000Hz,  meaning the bandwidth is 2700Hz.  

### Continuous Wave CW

CW is the most simple modulation scheme. It's basically Morse code, in which an RF signal is turned on and off at specific intervals. 

### Amplitude Modulation AM

Varying the amplitude of a signal to add data is amplitude modulation. An AM signal is made of 3 signals working together:

1. Carrier: steady unmodulated signal
2. Upper sideband USB: signal with a frequency higher than carrier
3. Lower sideband LSB: signal with a frequency lower than carrier

The carrier frequency itself doesn't have any information, only the sidebands do.

![Pasted image 20240429145547.png](/img/user/assets/Pasted%20image%2020240429145547.png)            ![Pasted image 20240429145547 copy.png](/img/user/assets/Pasted%20image%2020240429145547%20copy.png)
#### Single sideband SSB

Single sideband **suppresses one "side" of the AM wave**, to concentrate all of the signal's power in one sideband. Usually:

- USB used for VHF/UHF (30-300MHz and 300MHz-3GHz)
- USB/LSB used for MF (0.3-3MHz) and HF (3-30MHz)

However, **ham radio standardisation means that you should**:

- Use USB for >10MHz
- Use LSB for <10MHz
- Exception!!! Use USB on the 60m (5MHz) band. 

### Frequency/Phase Modulation FM/PM

As the name implies, FM changes the frequency to add data, and PM changes the phase.

**Note that PM and FM are referred to by FM unless otherwise stated**. 

FM has excellent noise rejection, and is **used by most VHF/UHF repeaters**. 

FM is also **commonly used on packet radio for VHF/UHF**, where the data is encoded as audio tones and hence allows simple FM voice radios to be used for data transmission.

### Modulated Signal Bandwidth

**SSB AM has power concentrated into a narrow bandwidth, making it suitable for long range comms on VHF and UHF bands**. It performs better than FM or full-AM. 

The highest range can be achieved with narrow CW signals, especially in noisy situations. 

CW and SSB are referred to as **weak signal modes** because they work easily even in weak signal situations. JT65 and FT8 are some of the protocols used to transmit digital data reliably in weak signal situations.

## Transmitters and Receivers

This section introduces you to common controls on a radio and functionality, basics of dealing with interference and practical techniques. 

### Selecting band (frequency) and mode

All radios whether transmitting or receiving have a band and mode selection. 

Amateur radio has one advantage: we can tune to any frequency in amateur bands. Modern units include a keypad for you to key in the frequency. 

The commonly available modes are:
- SSB: USB or LSB
- AM
- FM
- CW/Morse
- Data

### Transmitter specific functionality

Transmitter power can be controlled using a power control knob. **Push to talk or PTT allows you to switch between receive and transmit**. VOX (Voice operated Transmitter) does the same thing as a push to talk button but triggers based on voice. 

When choosing a transmit frequency, **we must be careful to not set the frequency right at the edge of the band**, because you are legally required to keep your entire bandwidth within the specified band. Simple example: given a FM voice signal of 15kHz bandwidth, your carrier frequency must be at least 7.5kHz away from the band edge. Preferably, this signal should be 10kHz from the edge. 

If you want to send Morse code, you can either Hand Key using a Straight Key (hand motion = signal) or use an **Electronic Keyer with a paddle** which generates more exact dots and dashes. Using a keyer + paddle is much faster than a straight key. 

To prevent interfering other stations when adjusting a transmitter, use **a dummy load (thicc resistor) to absorb the output power.**

#### Emission of spurious (unwanted) signals

Excessive modulation -> distortion of speech and interference. 

For FM specifically, overmodulated FM will **overdeviate**, which causes interference on other channels, and causes noise/distortion at peaks of voice known as "breaking up". Preventing this is as simple as reducing the gain or moving away from your mic. 

For AM/SSB specifically, overmodulation is caused by an overly loud input. 

### Receiver specific functionality

AF gain is the simplest control to understand: it's the volume! 

RF gain adjusts the sensitivity of the receiver.

**Automatic Gain Control or AGC adjusts the sensitivity to keep the volume constant for both strong and weak signals**, somewhat like volume normalisation on an MP3 player.

**Squelch circuitry mutes the receiver's audio when no obvious signal is present**, meaning you don't have to keep listening to noise.

#### Selectivity and Sensitivity

**Sensitivity is the ability of a given Rx to detect the signal in the first place**, such as a voltage level that represents the minimum detectable signal level. **Attaching a pre-amp can "boost" the sensitivity of an Rx**, by connecting it between the antenna and the Rx. 

**Selectivity how well an Rx discriminates signals from one other and plucking out only relevant information.** A highly selective Rx means that it operates well even in a noisy environment. 

#### Filters and Tuning

Filters reject unwanted signals. Receivers use only band pass filters, classified into **wide and narrow filters**. 
- Wide filters of approx. 2.4kHz: used for SSB
- Narrow filters of approx. 500Hz: used for CW and data

**Multiple receive bandwidth choices means having multiple filters, reducing noise further.**

**Receiver Incremental Tuning or RIT** is used in SSB or CW where you can change your Rx's frequency without affecting Tx frequency. Some radios call it Clarifier or as a CLAR button.

**Noise blankers** can remove specific types of noise on the RF spectrum from entering the receiver, such as power line arcing, motor connect and disconnects, or vehicle ignition systems. 

### Power Amplifiers 

If you have a small handheld radio or SDR unit, you can **use an RF power amp to increase the output**.

Take note that if you are transmitting SSB or CW, **you need to configure your power amp for those modes by pressing the CW/SSB switch on the panel**. Your antenna must be capable of handling the higher power, and take care of RF exposure. 

### Transverters

**Transverters integrate multiple mixers to convert frequency bands, thus allowing one transceiver to use multiple bands**. If you have a rare frequency and mode combination that isn't supported by by your transceiver, you can use a transverter to effectively convert it to that band.  

## Digital Comms

**Morse code can be a part of digital communications** as a low bandwidth radio system. 

Digital radio transmissions combine modulation (adding data to a carrier wave) with a protocol (the format of how data is packaged), which can include great features like error correction and so on.

### Amateur Digital Modes

Common digital modes include:

- **HF**
	- Radioteletype (RTTY) with 5-bit Baudot
	- PSK31 Keyboard-to-Keyboard
	- FT8/WSPR for weak signal
	- PACTOR/WINMOR for Winlink
- **VHF/UHF**
	- Packet radio / AX.25
	- B2F for Winlink
	- JT65 for EME
	- MSK144 for scatterpath
	- 802.11 WiFi adapted for VHF/UHF bands

In addition, there are digital voice protocols.

#### Packet networks

Most commonly used in UHF/VHF on simplex (TxRx are same frequency) channels 145.01-145.09MHz. FSK is used in a system, and you typically get a throughput of 400/3000bps (VHF and UHF respectively). Packets contain a header with checksums and if the data fails the checksum, **the receiver side can emit ARQ** (automatic repeat request) to request for retransmit.

#### Keyboard-to-keyboard

There are also digital modes for real time communications between people like a radio based chatroom. Most popularly used is **PSK31 which is phase shift keying 31 baud**. This works remarkably well even in noisy conditions.


#### APRS

**APRS stands for Automatic Packet Reporting System which is a packet radio+GPS combo**. There's freely available repeaters that rebroadcast and receive these transmissions, and visualises all the stations on a map. APRS allows the radio operator to send location specific information like weather.

### Setup for Digital Comms

![Pasted image 20240430140525.png|500](/img/user/assets/Pasted%20image%2020240430140525.png)

The figure above shows a typical setup for how a station is configured to use digital modes. TNCs  (Terminal node controller) are used if you want a standalone device that acts as a modem.  

Assuming you use a standalone TNC, it's connected via RS232 or USB for the computer to emit the correct audio signals for transmission, and connected via audio cable to the transmitter to transmit the data.

Alternatively, you can use your computer's sound card which can do all that in a software-defined manner. 

### Gateways

**Gateways provide a link between the Internet and radio** and most gateways are meant to forward messages.  Common gateways include APRS and Winlink RMS. 

## Power Supply / Battery

The wiring between the power source and radio should be thick and short, because **thin and long wires cause excessive resistance resulting in improper operation of the radio, causing interference or distortions.**

**Most transceivers use 12V**, but certain radios work better with 13.8V which is convention with vehicle power systems. 

### AC PSU

**A regulator circuit controls the voltage output from a PSU** to ensure stability. 

You will need to consider **multiple factors in sizing your PSU:**
1. Total current of everything connected
2. Tx efficiency at full power
3. The PSU's heat dissipation capability
### Vehicle Electrical

When tapping power from a vehicle, there are more things to take note:

- **Alternators inside the vehicle causes noise**, which is heard as a high pitched whine that varies with your engine speed
- Connect the radio's negative lead either with the negative battery terminal or the vehicle body's battery ground lead. Newer vehicles have BMSes and you need to connect your radio into that instead
### Batteries

![Pasted image 20240430142056.png|500](/img/user/assets/Pasted%20image%2020240430142056.png)

Here's a **list of common batteries**.

Lead-acid batteries when **charged and discharged too quickly will vent hydrogen gas, which may lead to an explosion**. 









