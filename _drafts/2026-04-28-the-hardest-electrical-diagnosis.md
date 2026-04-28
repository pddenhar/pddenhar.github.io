---
layout: post
title: The trickiest electrical engineering diagnosis of my career
custom_css: syntax.css
excerpt_separator: <!--more-->
---
I've worked on several products that have used the [PowerSTEP01](https://www.st.com/en/motor-drivers/powerstep01.html) integrated stepper driver, which combines a motion controller, gate driver, and MOSFET h-bridge into one package. Since the beginning we’ve had issues with large current ripple and noisy commutation of steppers with unpleasant frequencies in the audible range (2kHz - 8kHz).

<!--more-->
![Example of a trace taken from a current probe on the stepper’s A winding]({{ site.url }}/images/powerstep01/image.png)


## Stepper Driver Theory
# Peak Current Control
 
ST Microelectronics (and most other stepper driver manufacturers) use peak current control to maintain the desired current amplitude in each stepper coil. This means that current is not continuously measured during stepping. Instead, the MOSFETs are continuously switched on and off for short (5us-30us) periods and the current is compared with a reference value during each on-off cycle. When the current reaches the desired peak value, the MOSFETs switch from on to off. After a fixed decay time (Toff), the cycle starts over and the MOSFETs turn on.

