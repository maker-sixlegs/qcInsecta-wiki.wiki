Diversas consideraciones sobre código a contemplar en la programación:

`function tare()`
> Just like you've calculated your scale value, you need to calculate your offset (e.g. 77). You then manually set it in setup() section using scale.set_offset(77).

> The function tare() sets the OFFSET parameter to the currently measured weight. This causes function get_value() and consequently also function get_units() to return zero (see HX711.h in de code section). Therefore you should include this function in the setup section of your sketch and not in the loop section. It is advisable to average over a number of readings, for example 20: tare(20). I am not sure why, but in seems common practice to include a considerable delay (f.e. 1 second) after the call to the function tare(20).

`function set_scale()`
> The function set_scale() sets the SCALE parameter to the float value between the parenthesis. Omitting a value sets SCALE = 1.0 You should set SCALE to such a value that the output from function get_units() is what you want it to be. For example: you have 1 kg on the scale and want an output in grams, then you have to set SCALE to such a value that get_units() returns 1000. Another example: you have 5 kg on the scale and want an output in kg then you have to set SCALE to such a value that get_units() returns 5. You should include this function in the setup section of your sketch and not in the loop section. Also here it is advisable to include a delay (experiment with it ).

`get_units()`
> The function get_units() should give you the "clean" weight, without the need to do any further corrections. And, as you did, it is advisable to average over a number of readings: get_units(10)

`offset in EEPROM`
> In my systems I store the offset in EEPROM, and can send a serial command to tare at any time. I also have an auto-tare function in my host code that triggers when the weight (and noise level) is below a certain threshold.This compensates for drift over time and temperature, which is normal in load cells, but also accumulation of debris.

`convert to mV`
> float resultADC = (analogRead12(A0)/4.056)*1.65


***
