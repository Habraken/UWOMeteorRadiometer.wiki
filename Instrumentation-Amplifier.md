# Description

A two channel Instrumentation Amplifier around the LMC6464 and 2x INA134 with the REF43 2.5V voltage reference. The output of each channel is fed into a differential input channel of the ADC, with the negative input connected to the 2.5V voltage reference. This amplifier implementation requires a +5V and a -5V rail.
The input stage is build around 2 opamp's of the LMC6464, while the output stage is INA134. No filtering of the signal is applied.

<img width="821" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162071329-275bfb64-febb-4f27-a1e4-83492bc16837.png">

2nd channel, Voltage reference and ADC not shown.

(Source: "Design with Operational Amplifiers and Analog Intergated Circuits" by Sergio Franco)

---

<img width="515" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162063820-8ac0e932-6f80-43d4-8fb1-6c3cc7605398.png">
<img width="549" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162063459-6a113a79-f374-4672-95f6-206408ece644.png">

It's getting crowded...

---

# First test results
50 SPS (to make use of the ADC build in filter to reduce 50Hz interference.) Wifi is on.
Each amplifier channel is connected to three BPW34's. The output of one channel is connected to CH[1] of the ADC, while the other channel is connected to CH[3]. CH[0] and CH[2] are shorted.

# Led = off

<img width="311" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162062002-ed7977d2-1dbb-414c-8ecb-53d88913c892.png">

Readings in counts.

<img width="338" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162069050-6e9c4949-86fc-4acc-a48c-f16310cad264.png">

Readings in volt.

# Led = on

<img width="296" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162061195-640af5ff-5f35-46b2-b1f0-ab5a88dcd252.png">

Readings in counts.

<img width="331" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162069567-dc573254-74c7-4809-b175-45013e528d00.png">

Readings in volt.

# First Impressions

It appears that this version of the amplifier shows less drift and a very good common mode rejection. The sensitivity should be very similar as the original (2018) version. It is a bit more complicated and requires a dual power supply. All filtering is currently done by the buildin programmable filter of the ADC. Additional external filtering is required when sampling at the target rate.

### Sampling @ 3750 SPS

<img width="322" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162074766-0f5182c6-1c4d-4b8b-b3fa-d554ab250101.png">

At this rate the noise is about 5mV RMS. This could probably be significantly improved with a proper pcb, some increased distance from the raspberry pi and shutting down of the raspberry pi radios.
