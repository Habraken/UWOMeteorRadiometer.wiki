Mean[^1] and Standard deviation[^1] based on a 1000 samples
ADC in differential mode, PGA = 2, Buffer = Enabled, Differential inputs shorted with jumpers.

Bluetooth on the Raspberry Pi disabled.

<img width="535" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/161829151-d803a947-a2fb-4bc9-88cb-e219e0e64b42.png">

<img width="409" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/161834179-5cc218a1-e9f6-490b-88eb-5d937ff9f1c9.png">


# Wifi ON

|     | 5 SPS    | 50 SPS   | 500 SPS   | 1000 SPS     | 2000 SPS
| --- | ---      | ---      | ---       | ---          | --- 
CH[0] | -404 (2) | -404 (7) | -411 (49) | -430 (29)    | -445 (66)
CH[1] |   28 (1) |   26 (3) |   23  (9) | 2400 (19800) | 1561 (16000)
CH[2] |   37 (2) |   36 (3) |   33  (9) |  215 (5059)  | 2091 (16000)
CH[3] |   67 (2) |   65 (3) |   63  (6) |   54 (2071)  | 35   (9)


# Wifi OFF

|     | 5 SPS    | 50 SPS   | 500 SPS   | 1000 SPS     | 2000 SPS
| --- | ---      | ---      | ---       | ---          | --- 
CH[0] | -377 (1) | -353 (3) | -349 (33) | -395 (91)    | -436 (130)
CH[1] |    8 (1) |   32 (1) |   34  (6) | 3300 (38800) |  -30 (66)
CH[2] |   18 (1) |   43 (1) |   45  (6) |  877 (24000) |  -23 (112)
CH[3] |   47 (1) |   68 (1) |   68  (5) |   46 (8)     |   11 (127)

[^1]: Values = counts, (standard deviation = counts)

# Datasheet ADS1256

<img width="872" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162563916-7e263f15-1110-4418-aa7b-bd906423a3d7.png">

# Datasheet ADS1263

<img width="867" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162564189-3987181e-e53c-4efa-b922-881ea7db5775.png">


# Conclusion

--From this test it could be concluded that for any sample rate > 500 SPS things may get very very difficult.--

The previous conclusion was not correct. What showed up as noise was faulty data on the SPI bus. The SPI clock in my modified demo program was set to 20 kHz. I think at higher SPS rates this is not fast enough to clock out all of the data on time.

After I have increased the SPI clock to 200 KHz I observed far better noise values, with shorted input pins. See below:

<img width="333" alt="afbeelding" src="https://user-images.githubusercontent.com/5185118/162778750-4a7e5cde-1371-4acb-9862-89dd500abcc1.png">

This session was recorded with an SPI clock of 200 KHz and 2000 SPS, WiFi = Off.
I do believe that although I set the sample rate to 2000 SPS, I think we never actually achieve this with python code.
