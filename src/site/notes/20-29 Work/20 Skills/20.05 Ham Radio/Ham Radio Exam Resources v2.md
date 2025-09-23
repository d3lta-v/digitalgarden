---
{"dg-publish":true,"permalink":"/20-29-work/20-skills/20-05-ham-radio/ham-radio-exam-resources-v2/","created":"2025-09-23T23:08:21.311+08:00","updated":"2025-09-23T23:10:23.319+08:00"}
---

Handbook: [[IMDA-Amateur-Handbook.pdf]] (2022 version, may be outdated)
Frequency allocation: [[SpectrumChart.pdf]]

^ These handbooks should be your SOP and reference whenever you need to operate your radio!

Spot frequencies for UHF are:
- CW 432.000 MHz,
- SSB/CW 432.200 MHz,
- RTTY/FAX 432.600 MHz,
- FM simplex 433.625 MHz and 433.650 MHz.

When established as a mobile or portable station, the call-sign shall be the call sign allotted to the general station followed by /M or /P

Questions:
- How illegal is it to listen (and specific frequencies to avoid)?
- Transmit on 70cm and 2m: requires written approval and how to get them? (and especially when working satellites v/u or u/v)
- Fun projects for a university: need to build your own antenna, choice of topic of either sensing or healthcare. 


## Common UHF ops in SG

UHF comms is allowed on 430 – 440MHz with the following specific frequencies used for these purposes:

![Pasted image 20240705215615.png|500](/img/user/assets/Pasted%20image%2020240705215615.png)

## Common VHF ops in SG

144-146MHz can be used for VHF, with the lower end of the band reserved for CW. I assume that means only 145-146MHz should be used for VHF comms

## Walkie Talkies frequency and power

In Singapore, the only correct way to use license free walkie talkies is to use these frequencies and power levels according to the [Telecommunications Act](https://sso.agc.gov.sg/SL/TA1999-N1?DocDate=20170301&ProvIds=Sc1-):
- PMR446 standard, 446.0 to 446.1MHz with a 0.5W ERP
- 446.3250 - 446.4750MHz with a 0.5W ERP

All other walkie talkies exceeding this limit must apply for the [Localised Private Network (Multi-Channel Radio-communication) Licence](https://iris.imda.gov.sg/application/localised-private-network-(multi-channel-radio-communication)-licence), but you will still be limited to 1W ERP, with a total cost of $115 per annum.

List of frequencies to avoid (reason):
- 145.025 (Repeater)
- 145.625 (Repeater)
- 432.0 - 432.150 (CW only)
- 432.150 - 432.5 (SSB/CW only)
- 432.5 - 432.8 (RTTY only)
- 433.425 (Repeater)
- 433.625 (Spot amateur FM)
- 433.650 (Spot amateur FM)
- 438.425 (Repeater)
- 446.0 - 446.1 (PMR446)
- 446.325 - 446.475 (unlicensed band)

A Baofeng radio has a bandwidth of 0.025MHz on wide mode and 0.0125MHz on narrow mode. 

Therefore, if you're operating amateur systems, avoid these frequencies. Furthermore, avoid the spot UHF frequencies. My (non-exhaustive) recommendation for frequencies is therefore:

VHF: 
- 145.125
- 145.15
- 145.175
- 145.2
- 145.225

UHF:
- 433.4 (bandwidth occupied: 433.3875 - 433.4125)
- 433.45 (bandwidth occupied: 433.4375 - 433.4625)
- 433.475
- 433.5
- 433.525
- 433.55
- 433.575
- 433.6

Singapore repeaters use CTCSS tone 156.7 Hz, so avoid using this particular CTCSS tone just in case.

We will use DCS over CTCSS tones for our radio applications. 

## Application

Application process guide: ![[fcc_guide_v2_1.pdf]]

Study resources:
http://hamstudy.org/

Question pool:
http://www.arrl.org/question-pools

## Exam Information

35 questions of MCQ on:

- Rules of ham radio
- Operating procedures
- Electronics

Entire exam takes less than 1 hour. 

Once you pass the exam, you will obtain a Certificate of Successful Completion of Examination, which is then used to file your license with the FCC. 

Study tips:
- Answer the questions at the start of each section to test whether you already know these things, skip if you want to
- You must review the chapter on Licensing Regulations and Operating Regulations because those are rules that need memorisation

