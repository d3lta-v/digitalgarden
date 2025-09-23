---
{"dg-publish":true,"permalink":"/20-29-work/20-skills/20-05-ham-radio/chapter-6-communicating-with-others/","created":"2024-04-30T14:25:31.536+08:00","updated":"2025-09-23T23:09:47.156+08:00"}
---

This chapter focuses on ham radio etiquette. 

## Band planning

**Band plans are voluntary agreements, NOT regulations**. Stations are expected to operate flexibly, and amateur radio is the only service that can tune as they like and use multiple modes within their allocated bands. 

The full band plans can be found on ARRL's home page. 

## Making Contacts

Ensure that you are licensed to use this band. Technician license allows >50MHz with some restrictions. HF is much more restricted. 

### Repeater Contacts

Repeaters are unique contact points. They are like a sort of social club with regular users and specific manners to follow:

1. Listen first: so you don't transmit when someone else is
2. Transmissions should be short
3. Identify at start of contact: state your callsign and the suffix "is monitoring", as in, "9VZYP is monitoring"
4. Pause between transmissions to wait for others to transmit

Repeaters are much stronger than individual transmitters usually, **so you should just give your callsign to let people know you're on air.**

Listen to learn! 

To respond to a station 9VXX just say: **"9VXX this is 9V1ZP"**.

**Distorted audio can be caused by low batteries, or accidentally bumping the knob, or a bad location causing RF weirdness.**

FYI: Signal reports are useful information on how well a Tx is operating on a repeater, in order of best to worst signal:
1. Full quieting
2. White noise
3. Scratchy
4. Mobile flutter
5. Dropping out
6. Breaking up

### Simplex Channels

Simplex is the simplest type of radio communication: just agree to have two people talk on the same frequency! 

You need to use the **Reverse Split (REV) function on your radio to swap your Tx and Rx frequencies**.  

Simplex is good because **it avoids tying up a repeater**. 

A technique for finding stations is to listen on a repeater's input frequency. Some **weak stations does not exceed the squelch threshold** of the repeater station and you might receive that station better than the repeater does. You can move it to simplex by asking if they are on the repeater and tell them to meet you on another frequency.

**The US national simplex calling frequency on the 2m band is 146.52MHz, and 70cm band is 446MHz.**


### SSB, CW and Digital Contacts

This is a bit different from using fixed channels with repeaters. 

**Attract the attention of other stations by making a "call" that is long enough for someone else to notice, and identify you by callsign**. This is accomplished by **calling CQ (meaning calling any station)**.

**Ensure that:**
1. You can use the frequency, this should be obvious
2. The frequency is not being used by others (5-10 seconds check will do)
3. Ask if the frequency is used followed by callsign

**To answer a CQ-ing station, reply with their callsign and identify yourself.**

### Q-signals

Q signals are shorthands from earlier Morse eras of communication.

A few main Q signals you need to remember:
- **QRM (n)**: Your transmission has interference of level n (1-5)
- **QSY (n)**: Change frequency to n kHz and we will continue from there

### DXing and Contesting

DXing is the act of trying to contact distant stations (DX), usually thousands of kms for HF (6m), over the horizon for VHF/UHF, and long line of sight for microwave (S band). Usually people use SSB or CW for DXing.

You can use a **grid locator to identify others and yourself** when DXing, using the **Maidenhead Locator System**.

**The act of contacting as many stations as possible in a fixed timeframe is called a radio contest.**

When contacting another station in a contest, **send only the minimum information needed to identify your station**.

### Video

Some people transmit amateur TV (ATV) on UHF bands. Commonly, people use **NTSC fast-scan colour** signals, especially as NTSC is already obsolete. 


### Foxhunting

Foxhunting is the activity of locating a hidden transmitter, **and has practical elements in helping to locate downed aircraft, lost hikers and sources of jamming/interference**. 

A **very basic setup for foxhunting is simply a portable radio and directional antenna.** 



## Usage of Repeaters

Repeater contacts has some differences in SOP compared to SSB/CW/digital contacts.

### Step 1: Finding repeaters

You need a repeater directory or use the **scanning function of your radio to find actively transmitting repeaters**.

Repeaters regularly send out automated identification messages, in voice or Morse code.

### Step 2: Adjusting for offset/shift

Every repeater obviously has a difference between the input and output channel's frequency. **This difference is known as offset/shift.** This shift is standardised for most repeaters, as seen in the table:

![Pasted image 20240502145847.png|300](/img/user/assets/Pasted%20image%2020240502145847.png)

**Common repeater offset frequencies for 2m (144MHz) band is $\pm$ 600kHz.** 

This allows us to just remember one frequency for the repeater instead of 2. 

### Considering linked repeater systems

Some repeaters **are linked to other repeaters, which stores and forwards signals from one to another**. Alternatively, they can also help bridge different bands, allowing people with only one band's equipment to talk to people on a very different band.


### Repeater Access Tones

Repeaters will only repeat for you if you give it a specific tone, to indicate you want to retransmit this signal. 

FRS/GMRS radio users call this **privacy codes/privacy tones**. If you can hear a repeater and somehow you can't use it, you **probably got the code wrong.**

FYI: you can also set up your own filter based on tones, so only people with the correct tone can contact you, called tone squelch. 

### Understanding digital repeaters

Ham radio is often used in conjunction with the Internet. 

**The Internet Radio Linking Project (IRLP) links multiple repeaters together using VoIP.** IRLP and EchoLink are the oldest digitally linked systems.

**You can obtain a list of internet linked repeaters by subscribing to online repeater listings or from online lists.**

The key difference between IRLP and EchoLink is that IRLP requires audio to be transmitted **into** the system using radio (but you can listen directly online). EchoLink on the other hand is **okay with you transmitting online but you are required to send your license in**. 

Crucially, these digital repeaters are different compared to normal repeaters in one way: you have to know the **repeater control code, and dial that in using DTMF tones** in order to access the repeater on the air. 

**Digital Mobile Radio (DMR)** is a system for time-multiplexing 2 digital voice signals on a single repeater channel with a bandwidth of 12.5kHz. Talk groups organised with such a **system allows multiple users on a single channel without being heard by other users**. You can **join a talk group by programming your radio with the talk group's ID.**

## Nets

Nets in radio terminology is like a conference call of multiple stations on the same frequency. Since they are all half duplex and is likely to conflict (2 people transmitting at once), specific procedures needs to be developed to deconflict. 

We will only focus on emergency service and public service radio nets in this section. They are mainly used to pass emergency messages and coordinate reporting/response. 

**Traffic is the specific formal structure to send and receive messages on a net.** 

### Net structure

**In an emergency, your station is obliged to "break in" the net by saying "Priority / Emergency \<callsign\>" to indicate the emergency nature of your message**.

The **Net Control Station (NCS)** and all members of the net will suspend lower priority operations and respond to the emergency.

It is important to not disrupt a net once you are accepted in. **Do not transmit unless requested or authorised.**

### Exchanging messages on a net

Your job when exchanging messages on an emergency net **is to pass messages accurately, exactly as it is written/spoken.** Usually messages are formatted as radiograms, or ICS-213. A sample of an ARRL radiogram is shown below.

![NTSOKRadiogram-1024x682.png](/img/user/assets/NTSOKRadiogram-1024x682.png)


In a radiogram there is a **preamble, a unique identifier for each message so it can be tracked as it moves through ARRL's systems**. The preamble includes:

- Number: unique ID for the station that made the radiogram
- Precedence: importance
- Handling instructions
- Station of origin
- **Check: number of words in the radiogram**
- Place of origin
- Time and date: when the radiogram is received
- Address: the destination address

**When using voice messages, unusual words and proper names are spelled out using phonetics to ensure spelling.**

## Public Service Communications

Obviously, real emergencies are rare but what you can do to participate in a net is by supporting public events. 

### ARES and RACES

These are the 2 largest emergency response organisations, Amateur Radio Emergency Service and Radio Amateur Civil Emergency Service, **both of which provide emergency/disaster response comms**.

**ARES** specifically have members who **registered their equipment and qualifications to support government and NGO efforts.** Any licensed ham radio operator can participate.

**RACES** is created by the FCC **to assist in civil emergencies**.

### Threats to life and property

**You are bound to FCC rules at all times, even when using your radio supporting public safety.** A simple example is that you must not interfere with fire department frequencies. Even in an emergency situation, you obviously must not interfere with other government coordinated emergency operations happening on the radio. 

The only time when amateur station operators are permitted to operate outside the frequency privileges of their license class (i.e. technician) **is when there is an immediate risk to life or property, given that normal forms of communication are unavailable.**

## Satellite Operations

Sounds complicated, but what you really need is a radio that can transmit and receive on two separate bands.

**As long as you are licensed to transmit on the uplink frequency, you can contact a satellite.**

**Any amateur licensed for the 2m and 70cm bands can contact the ISS** using FM voice. The details is available on the AMSAT website. Callsign for FM to the ISS is NA1SS, uplink 145.990 downlink 145.800.

### Satellite definitions

- Apogee: highest point in the satellite's orbit away from Earth
- **Beacon: a specific signal from a satellite that tells you about itself**
- **Doppler shift: shift in signal frequency due to relative motion between the satellite and Earth**
- **Space station: any amateur station >50km from the Earth's surface**
- **Spin fading: signal that fades due to the rotation of the satellite**

### Tracking Satellites

You need **Keplerian elements or Keps if you want to find out whether a satellite will pass over you**. The software can figure out not just the location but the **amount of Doppler shift** as well! 

### Operating via Satellite

Satellites have operational **modes** which are the bands on which it is using the radio, and is indicated by letters. For example, **U/V means that the satellite is accepting UHF uplink and VHF downlink**. The data mode can also be anything, but usually **SSB, FM, CW and digital data** are the most common.

The best results are attained with a directional tracker that points at the satellite with a beam antenna (directional). Start out with antennas that are not super high gain so you don't have to point too accurately. 

**The satellite beacon data contains information about the health and status of the satellite. Anyone can listen in to satellite telemetry!**

Always use the **minimum amount of transmitter power to contact satellites because there's no point using extra.** The satellite's transmitter is usually much smaller so you just need to use the **same signal strength for your uplink as you do for downlink.**

