---
{"dg-publish":true,"permalink":"/20-29-work/20-skills/20-05-ham-radio/chapter-4-propagation-antenna-feed-lines/","created":"2023-12-29T13:51:56.781+08:00","updated":"2025-09-23T23:09:29.997+08:00"}
---

## Propagation

Propagation deals with how radio waves travel through air. It behaves somewhat like light, and the strength decreases the further away it is. RF waves can be reflected by anything in the way, including buildings, weather conditions and so on. Large static obstructions cause **radio shadowing**. Vegetation absorbs radio waves which result in greater range during winter since there's no leaves. Water in the air (fog/rain) absorbs microwave and UHF bands, but VHF and HF are not very affected.

**Range** is the distance in which a radio transmission can be received.

![Pasted image 20231229151412.png](/img/user/assets/Pasted%20image%2020231229151412.png)

The above image shows how shadowing works through **diffraction**. This type is specifically called **knife-edge diffraction** because the edge of the obstructing object is smaller than the wavelength. Diffraction here is caused by the edge of a solid obstruction which bends the wave around the obstruction. 

**Refraction** on the other hand, is a gentle bending of RF waves within the atmosphere (like how a laser bends in water). Refraction can actually help us, as it can counteract the curvature of the Earth and allow for Over the Horizon (OTH) communications, if aimed correctly.

**Multipath** is when multiple signals end up in the same receiver, and in the worst case (perfectly cancelling waveforms) the signal can be completely nullified. In the general case, multipath propagation from other distant stations causes irregular signal quality dips even if reception to the original station is good. It's possible to mitigate this by simply moving your antenna a bit to get out of the "cancelled zone". To calculate how much you need to move, the "dead spots" are usually $1 / 2$ wavelength apart. In general, multipath distortions will result in higher error rates for digital data transmissions over VHF/UHF.

**Mobile flutter/picket-fencing** occurs when the VHF/UHF transmitter is moving, in which the signal strength goes up and down rapidly. This relates to the concept of "dead spot" just now, because the moving transmitter is moving through the dead spots rapidly.

![Pasted image 20231229153442.png](/img/user/assets/Pasted%20image%2020231229153442.png)

**Tropospheric propagation** is possible when you are using frequencies of VHF or above. How this works is that layers of air in the upper atmosphere form structures called "ducts" that can guide signals for long distances. These layers are caused by weather fronts or temperature inversions. It's possible to make a "tropo" contact of over 300 miles (approx. 480km). The diagram above shows 2 types of tropo transmissions, one with cool air below warm air, and the other being cool air trapped between warm air.

## Ionosphere propagation

The ionosphere that is between 30-260mi ASL is a layer of weakly conducting region of gas due to the ionisation of the molecules there, caused by UV radiation from the sun. It has 4 layers in order of ascending altitude: D, E, F1, F2.

![Pasted image 20231229154917.png](/img/user/assets/Pasted%20image%2020231229154917.png)

Depending on night/day and intensity of solar radiation, the layers could either refract (for E, F1, F2 only) or absorb (D, E only) radio waves.

Reflecting your radio waves off the ionosphere is called **sky wave propagation** aka **skip**, and is possible via layers E and F, which refract so hard they actually reflect the wave. Note: higher frequency is bent less than lower frequency waves. Each reflection from the ionosphere is called a **hop**, where the radio wave is being reflected between the ionosphere and the ground multiple times.

This is the key feature that allows very long distance communication.

**Why can't VHF and UHF be used in this way?** Due to their high frequency, they'll pass right through the ionosphere. UHF ground-to-ground systems must almost certainly use a repeater.

**During elevated sunspot activity**, more UV rays bombard the ionosphere allowing for even higher frequencies to be sent through tropo systems (10m HF band possible, 6m HF or 50MHz at highest sunspot activity within the F layer).

**Sporadic $E$ or $E_{s}$/E-skip propagation** occurs at all points in the solar cycle, when the E layer can reflect VHF and UHF for brief periods of time. Most commonly occurring during early summer and mid-winter. This is effective for 10m, 6m and rarely 2m bands.

**Auroras** can also reflect VHF signals due to the sheets of charged particles that create the beautiful look, but will distort the signal easily due to constant changing.

**Meteor scatter** is when meteor trails act as a reflector, and only lasts a few seconds. Optimally use the 6m band and contact can be made up to 1500mi.

FYI: there's a certain lowest and highest frequency range that could be used in sky wave propagation. Too low or too high and it wouldn't work.

![Pasted image 20231229202828.png](/img/user/assets/Pasted%20image%2020231229202828.png)


## Basics of Antenna and Radio Waves

Fundamentally as we've learnt in TechWorld, an RF wave consists of both electrical and magnetic energy. The E field and B fields (not the ionosphere stuff!) oscillate at the same frequency as the RF current within the antenna.

### Polarisation

**Polarisation is the direction of the E-field in the RF wave**. Horizontally polarised simply means the E field is horizontal, and same goes for vertical. 

It is important to match the polarisation of the E field of the wave and the element of the antenna, in order to create the maximum amount of signal received in said antenna. In a physical example, this is why you want to hold your handheld radio with its antenna aligned with the antenna of the receiving station.

**Signal strength suffers when TX and RX does not use the same polarisation**, as less current is created in the receiving antenna. 

**Ionosphere turns horizontal/vertical polarisation into elliptical polarisation** (with both horizontal and vertical elements, so you can use any antenna to receive and transmit using skip propagation. 


FYI: **feed point** is the junction between the antenna and the feed line connected to the antenna. The **feed point impedance** is defined by the antenna's RF voltage / RF current by Ohm's law. Ideally, an antenna is resonant when this impedance has no reactance element (i.e. all resistance). This feed point impedance at a given frequency depends on: frequency, nearby conductors, height above ground. 

FYI: The conductive parts of an antenna are called **elements**. If you have more than 1 element, that's called an **array**. **Driven element** is an element connected to a feed line, and **driven array** is an entire array of elements connected to a feed line. There are also elements that impact antenna performance but are not connected to a feed line called **parasitic elements**. 

### Gain

Gain is when you concentrate your antenna's signals in **one direction**, compared to a reference antenna. Gain merely **focuses RF power**, it does not create power.  

There are 2 ways to increase gain:
- Antenna creates RF waves that add together in the preferred direction and cancel in others (phased array)
- Reflecting radio waves so they are more focused (parabolic dish)

FYI:
Isotropic antennas are aka **ideal case** omnidirectional antennas. Gain is measured in dB w.r.t a reference antenna. dBd is used to represent gain w.r.t a dipole antenna's peak gain. Remember that gain is a relative measurement like voltage, measured against a reference (either isotropic or dipole). Radiation patterns describe how the gain of an antenna works. Commonly, an azimuthal and elevation pattern are visualised to show how much gain there is for a given direction.

**Note that radiation pattern can differ for different frequencies**

![Pasted image 20231230093222.png|300](/img/user/assets/Pasted%20image%2020231230093222.png)![Pasted image 20231230093233.png|300](/img/user/assets/Pasted%20image%2020231230093233.png)

You can notice the main lobe and side lobes which are regions with more gain and less gain respectively. The ratio of gain between a main and side lobe is called **front-to-side ratio**, whereas the ratio of gain between main lobe and the back of the antenna is called **front-to-back ratio**. Having high ratios for these two helps to reject noise from other directions when receiving.

**The decibel scale is important to understand**. 

- Power ratio: $10 \log \frac{\text{new power}}{\text{old or reference power}}$ or $\log \frac{\text{new power}}{\text{old or reference power}}^{10}$ (power of 10)
- Voltage ratio: $20 \log \frac{\text{new voltage}}{\text{old or reference voltage}}$ or $\log \frac{\text{new voltage}}{\text{old or reference voltage}}^{20}$ (power of 20)

Calculations for power log (e.g. 5W signal amplified to 10W signal, and 12W to 3W):
$$
\begin{align}
10 \log \left( \frac{10}{5} \right) &= 10 \log 2 = 3 \pu{ dB } \\
10 \log \left( \frac{3}{12} \right) &= 10 \log 0.25 = -6\pu{ dB }
\end{align}
$$

Calculation for voltage log (e.g. 1V to 5V, and 2V to 0.1V)
$$
\begin{align}
20 \log\left( \frac{5}{1} \right) &= 20 \log 5 = 14 \pu{ dB } \\
20 \log \left(  \frac{0.1}{2} \right) &= 20 \log 0.05 = -26\pu{ dB }
\end{align}
$$

### Feed lines

Feed lines are usually specialised cables that minimise power dissipated as heat known as **feed line loss** and prevents signal leakages. **With higher frequency, comers higher line loss**.

Majority of feed lines out there are coax cables because it's **easy to install and use**. The construction layers (from inside to outside) are:
1. Centre conductor
2. Centre insulation/dielectric
3. Shield (braided metal wires or foil wrap)
4. Jacket (the outermost layer of insulation)

Coax cables carry the signal on the surface of the centre conductor AND on the inner surface of the shield. 

**Hardline** coax cables are suitable for super low loss applications, but is difficult to bend as the shield is a solid tube of alu or copper.

### Characteristic Impedance

All feed lines have a characteristic impedance $Z_{0}$. Most **commonly ham radio uses 50ohms impedance**, but cable TV uses 75ohms, and open wire feed lines can be 300-600ohms.

### Standing Wave Ratio or SWR

![Pasted image 20231230225806.png|250](/img/user/assets/Pasted%20image%2020231230225806.png)

Ideally we want maximum power transfer from feed line to load, so we need to do impedance matching.

**Failure to do impedance matching results in excessive reflected power**, which is reflected by the load. The power that you want to have is **forward power**, the power that actually causes an effect. 

Reflected and forward power creates an interference pattern called a **standing wave**. We construct a ratio between the maximum and minimum of the interference pattern called the **standing wave ratio or SWR**.

**The lower the SWR is, the better. The minimum for SWR is 1:1 which results in a perfect match**.

When SWR>1, there is an impedance mismatch. **Remember that since feed point impedance changes with frequency, SWR also changes with frequency**. More SWR means more losses as heat. 

**Worse still, a very high SWR (>2:1) can damage your electronics** as the interference causes voltages in the feed line, and high voltages can backfeed and damage the transmitter's output stage. Well designed transmitters have protection circuitry that prevents damage. 

**Bad SWR can be caused by:** too short/long antennas that has very high feed point impedance. Bad feed line or feed connectors. Or just a simple loose connection.

## Practical Antenna Design

### Dipole Antennas

![Pasted image 20231230231917.png|500](/img/user/assets/Pasted%20image%2020231230231917.png)

The most basic antenna is a dipole which is a **straight wire of 1/2 wavelength, with a feed point somewhere in the middle**. 

Commonly dipoles are horizontally oriented (if lower frequency) and emit **horizontally polarised signals**. 

Dipoles can also be installed vertically, at an angle (sloping) or even an inverted V.

**Dipoles are strongest at its sides and weakest at the two ends**, the radiation pattern looks like a donut:

![Pasted image 20231230232419.png](/img/user/assets/Pasted%20image%2020231230232419.png)

### Ground Plane Antenna

![Pasted image 20231230232808.png|500](/img/user/assets/Pasted%20image%2020231230232808.png)

Sometimes called monopole antennas, usually they are **1/4 wavelength long**, feed point at the base of the antenna. The ground plane (or radials) acts like a 'ground mirror'. Optionally, you can also use a **5/8 wavelength** antenna which has improved performance as it focuses better towards the horizon but is just longer so less convenient. 

![Pasted image 20231230233026.png|350](/img/user/assets/Pasted%20image%2020231230233026.png)

The ground plane can be a single sheet of conductive material, or a bunch of wires radially arranged called radials. 


> [!NOTE] Conversion of dipole antenna length
> $\text{Length in ft} = \frac{468}{f}$ where $f$ is frequency in MHz
> 
> When practically designing dipoles, you want to use 490 as the constant in the numerator, as it is better to overestimate, and tune your antenna's length (i.e. find the resonant frequency) using an SWR meter, shortening the antenna as you go.
> 
> The rationale behind this method is to compensate for environmental effects such as conductors near the antenna.


> [!NOTE] Conversion of ground plane antenna length
> $\text{Length in ft} = \frac{234}{f}$ where $f$ is frequency in MHz
> Do note that at HF bands below 24MHz, this formula results in a very long antenna unsuitable for portable applications. 

### Directional Antennas

Previous antennas we see have pretty bad gain (i.e. no focus). A **directional beam antenna** has high gain, and both increases signal level and rejects noise. 

It is even possible to aim a beam antenna at a reflecting surface to bypass an obstruction!

Beams are made from multiple elements (single element antennas are like the dipole and ground plane antennas) such as Yagi antennas with the following radiation pattern:
![Pasted image 20240428213734.png|300](/img/user/assets/Pasted%20image%2020240428213734.png)

**Horizontal polarisation** is preferred for weak VHF/UHF transmissions because it results in less **ground loss**, which is the loss incurred when wave reflects on the ground.

More frequency, elements become smaller until they are impractically small. That's where **dish antennas** come in. 

### Feed lines and Equipment

Coax cables, like any other feed lines, induce a certain amount of **feed line loss**. Usually **larger diameter $\implies$ smaller loss**.

![Pasted image 20240429143345.png|500](/img/user/assets/Pasted%20image%2020240429143345.png)

Coax cables fail because the outer jacket is compromised, leading to **moisture contamination, the most common failure mode for coax cables**. **Water severely degrades the braided shield** resulting in increase of loss. Low loss air core coax cables needs additional water proofing. 

Coax cables are compromised by:
1. UV exposure degrading the plastic jacket
2. Bending the cable sharply causing the inner cable to touch the outer braid

There's lots of **connectors for coax cables**, most commonly:
- UHF PL-259 plug / SO-239 socket connectors: <400MHz
- Type N: >400MHz

The larger the connector, the higher power the transmitter is usually.

### SWR Meters and Tuners

SWR meters are placed in series with feed line at the output of a radio. Amateurs can use directional wattmeters to measure power flowing to antenna and power being reflected, and plug that into a LUT to find the SWR. 

![Pasted image 20240429144158.png|300](/img/user/assets/Pasted%20image%2020240429144158.png)      ![Pasted image 20240429144236.png|300](/img/user/assets/Pasted%20image%2020240429144236.png)

An antenna tuner is used when the SWR is too high for the radio to operate, and they are used to **match the impedance, until the SWR approaches 1:1**. 

### Antenna Analyser

![Pasted image 20240429144739.png](/img/user/assets/Pasted%20image%2020240429144739.png)

**Antenna analysers can show you the impedance and SWR without using a transmitter**, by passing a small amount of power into the antenna. 








