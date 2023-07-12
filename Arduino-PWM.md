# Arduino Pulse Width Modulation (PWM)

## Pulse Width Modulation

Pulse Width Modulation or simply PWM is a digital technique using which the amount of power delivered to a device can be varied. It provides a means of providing analog results with digital signals.

In PWM technique, a square wave is switched between on and off state. By changing the time the signal spend on “on” state versus the time the signal spends on “off” state, we can simulate a range of voltages between 0V and 5V. When this switching between on and off state is very fast, then the result is as if the output signal is at a stable voltage level between 0V and 5V.

One important term we need to discuss when dealing with PWM is Duty Cycle. It is defined as the ratio of the time for which the signal stays in HIGH state (on time) to that of the total time period of the signal (on time + off time).

In Arduino, there are 6 pins that are capable of generating such PWM signals. The following graph shows a comparison of different duty cycles and their corresponding voltage levels.

![Arduino-PWM-2](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/4f7abf5a-ab4f-400b-930f-5a10b613586d)

From the graph, it is clear that when the duty cycle is increased, the output voltage (or power delivered) is also increased. For 100% duty cycle, the voltage available is 5V and for 50% duty cycle, the voltage is 2.5V.

Coming to our tutorial, in order to generate a PWM signal, we need to learn about two functions in Arduino library: analogRead and analogWrite.

analogRead is a function which is used read the analog values from the analog pins of the Arduino. Arduino UNO board has 6 – channel, 10 – bit analog – to – digital converter (ADC). This means that the ADC in Arduino UNO will map the input voltages between 0 – 5V in to an integer value between 0 and 1023.

Hence, the analogRead function will return any value between 0 and 1023. The syntax of analogRead function is analogRead (analog pin no);

Since we are reading the analog voltages from the potentiometer at A0 pin, we need to write analogRead (A0); in the sketch. As it returns an integer value, a temporary variable of integer data type is created with it.

The next function is the analogWrite. It is a function which is used to set the duty cycle of the PWM signal for any given PWM pin.

The syntax of analogWrite function is analogWrite (PWM pin no, value);

The value indicates the duty cycle and must be a value between 0 (0V) and 255 (5V).

Coming to the actual sketch of the circuit for brightness control of the LED. The final sketch is shown in the following image.

![Arduino-PWM-3](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/6fbde490-37a0-4ef7-bd2c-481921b00bce)

From the above sketch, we can easily understand that the value returned by the analogRead function is stored in the temp variable. This value will be used to control the duty cycle of the PWM signal using analogWrite function.

But the range of values accepted by the analogWrite function is between 0 and 255. Hence, we need to perform some mathematical calculations to put suitable value in the analogWrite function.

![Arduino-PWM-1](https://github.com/RoboRaceOrg/Autonomous-Racing-Robot/assets/139197095/7f0a9d72-4e59-44c5-a2a1-b4d681340404)

Finally, the calculated value is put in the analogWrite function along with the PWM pin to produce a PWM signal.

When the circuit is built and sketch is uploaded to the Arduino, we can see that by changing the position of the potentiometer, the brightness of the LED is also varied.
