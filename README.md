# CMPEN 270 Honors Project

## Description
An analog keyboard circuit that generates the musical notes in a single-octave C major scale (C4-C5), with each note triggered by its own tactile switch.

### Schematics
The 555timer-buttons.asc file contains a schematic for the entire analog keyboard. The 555timer-prototype.asc file was used to test how different resistor values affect the frequency measured in an LTSpice simulation.

### Demo
https://youtu.be/cnLQn5EiMhM?si=gMC3GkukMJUSbSms

## Components
* 8Ω speaker
* 555 timer IC
* 5-9 volt battery
* Breadboard
* Tactile switches (x8)
* Capacitors: 10µF, 100nF
* Resistors: 1kΩ (x3), 2kΩ (x3), 3kΩ (x2), 13 kΩ

## Calculations
Using the frequency equation for a 555 timer in astable mode:

$$
f = \frac{1.44}{(R_A + 2R_B)C}
$$

Solving for $R_B$:

$$
R_B = \frac{\frac{1.44}{fC} - R_A}{2}
$$

| Note | Frequency (nearest whole number) | $R_B$ value (nearest kΩ) |
| :---: | :---: | :---: |
| C4 | 262 Hz | 27 kΩ |
| D4 | 294 Hz | 24 kΩ |
| E4 | 330 Hz | 21 kΩ |
| F4 | 349 Hz | 20 kΩ |
| G4 | 392 Hz | 18 kΩ |
| A4 | 440 Hz | 16 kΩ |
| B4 | 494 Hz | 14 kΩ |
| C5 | 524 Hz | 13 kΩ |

Starting with an initial $R_B$ value of 13kΩ, resistors between 1-3kΩ were added in series to generate the total $R_B$ resistance for each row in the chart above.
