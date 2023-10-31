# Signal Timing

<img width="1728" alt="Screenshot 2023-10-22 at 09 45 15" src="https://github.com/Habraken/UWOMeteorRadiometer/assets/5185118/f0ee04c7-c5e7-4d07-b639-1ad8800a2bc9">

The sampling frequency is about 2118 Hz, as measured with a Saleae, Logic 8.

The UWOMeteorRadiometer software utilizes the BCM2835 library to enable SPI communications with ADS1256 ADC.

During data capture the arm_freq will be 1500 MHz and the core_freq will be 500 MHz on a Raspberry Pi4 if no overclock or boosting was applied. The default bcm2835 SPI clock divider is 1024. Therefore the SPI clock will be 500 KHz. 
