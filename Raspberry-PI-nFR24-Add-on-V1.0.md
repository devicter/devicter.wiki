## Introduction 
Raspberry PI nRF24 Add-on for Raspberry PI platform. Integrated on-chip transceiver nRF24L01 + PA and LNA allows you to create a wireless connection between the terminal devices (sensors, etc.) and servers. The Raspberry PI nRF24 Add-on added all the ingredients needed to make Raspberry PI in a completely finished and inexpensive gateway to build a heterogeneous environment for the smart home. Many Open Source controllers and accessible library will allow you to create any kind of smart, wireless media of your choice.

<table>
    <tr valign="top">
        <td width="25%">Raspberry PI nFR24 Add on V1.0<br><a href="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/Raspberry_PI_nFR24_Add-on_face.jpg" target="_blank"><img width="500" src="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/Raspberry_PI_nFR24_Add-on_face.jpg"></a></td>
        <td width="25%">Raspberry PI nFR24 Add on V1.0<br><a href="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/800px-Rpi_nRF24.jpg"target="_blank"><img width="500" src="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/800px-Rpi_nRF24.jpg"></a></td>

    </tr>
</table>

***

## Features 

* 100% compatibility with Raspberry PI 2, 3
* Built on Arduino-compatible architecture (UNO DualOptiboot)
* Microprocessor ATMega328P
* Transceiver nRF24L01+ PA и LNA (antenna 2.4 G included)
* On board 64kb SPI flash / E2prom (for OTA firmware updates)
* On board ATSHA204A (for data encryption)
* RTS DS3231 (powered by supercapacitor)
* Built-in 2 clock button (Reset, Inclusion mode)
* Built-in 5 LED (Power, RX, TX, ERR, UPD(user))
* FTDI header similar to Arduino UNO
* Atmel programming ISCP header
* Micro USB for easy connection of 5 V
* Buzzer
* Open Source Home Automation Framework (from the Mysensors team)
* Dimensions 58 x 56 х 17 mm

***

## Layout and schematics

<table border="0" cellpadding="1" cellspacing="1" style="width:500px;">
	<tbody>
		<tr>
			<td><a href="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/800px-Rpi_nRF24_bottom.png " target="_blank"><img alt="" src="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/800px-Rpi_nRF24_bottom.png" style="width: 500px; height: 333px;" /></td>
			<td><a href="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/800px-Rpi_nRF24_top.png " target="_blank"><img alt="" src="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/800px-Rpi_nRF24_top.png" style="width: 500px; height: 333px;" />​</td>
		</tr>
		<tr>
			<td colspan="2" style="text-align: center;">​<a href="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/760px-Rpi_nRF24_sch.png " target="_blank"><img alt="" src="https://github.com/devicter/devicter/blob/master/Images/RPI_addons/RPI%20Add-on%20V1.x/760px-Rpi_nRF24_sch.png" style="opacity: 0.9; text-align: start; width: 250px; height: 150px;" /></td>
		</tr>

	</tbody>
</table>

***
## Interfaces
* ATmega 328P 16 MHz
 *  D0 - RX (Foca, RPi)
 *  D1 - TX (Foca, RPi)
 *  D2 - RF_IRQ
 *  D3 - INC Button
 *  D4 - Led4 RED (ERR)
 *  D5 - Led3 YELLOW (TX)
 *  D6 - Led2 GREEN (RX)
 *  D7 - NC
 *  D8 - MEM_CS (AT25DF512C-SSHN-B)
 *  D9 - RF_CS
 *  D10 - RF_CE
 *  D11 - MOSI
 *  D12 - MISO
 *  D13 - SCK
 *  A0 - NC
 *  A1 - NC
 *  A2 - NC
 *  A3 - ATSHA204A (Crypto)
 *  A4 - NC
 *  A5 - NC

* Raspberry Pi 
 * I2C: RTC (DS3231), Memory (AT24C256)
 * GPIO2 - SDA
 * GPIO3 - SCL
 * GPIO17 - Reset ATmega328
 * GPIO27 - RES Button
 * GPIO22 - Buzzer
 * GPIO14 - D0 ATmega328 (RX)
 * GPIO15 - D1 ATmega328 (TX)
 * GPIO18 - Led5 BLUE (UPD)

***
##  Libraries
### Necessary library

***
## Questions and Answers



