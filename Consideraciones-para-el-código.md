- Ojo sobre la programación de la librería HT711
> The function tare() sets the OFFSET parameter to the currently measured weight. This causes function get_value() and consequently also function get_units() to return zero (see HX711.h in de code section). Therefore you should include this function in the setup section of your sketch and not in the loop section. It is advisable to average over a number of readings, for example 20: tare(20). I am not sure why, but in seems common practice to include a considerable delay (f.e. 1 second) after the call to the function tare(20).

> The function set_scale() sets the SCALE parameter to the float value between the parenthesis. Omitting a value sets SCALE = 1.0 You should set SCALE to such a value that the output from function get_units() is what you want it to be. For example: you have 1 kg on the scale and want an output in grams, then you have to set SCALE to such a value that get_units() returns 1000. Another example: you have 5 kg on the scale and want an output in kg then you have to set SCALE to such a value that get_units() returns 5. You should include this function in the setup section of your sketch and not in the loop section. Also here it is advisable to include a delay (experiment with it ).

> Finally, in de loop section, the function get_units() should give you the "clean" weight, without the need to do any further corrections. And, as you did, it is advisable to average over a number of readings: get_units(10);

- Interesante para tener en cuenta:
`In my systems I store the offset in EEPROM, and can send a serial command to tare at any time. I also have an auto-tare function in my host code that triggers when the weight (and noise level) is below a certain threshold.This compensates for drift over time and temperature, which is normal in load cells, but also accumulation of debris`

Temperature Sensitivity
From the CZL635 Spec Sheet link below:

Temperature Effect on Span 2.5 g/°C
Temperature Effect on Zero 5 g/°C
From the CZL602X Spec Sheet link below:

Temperature Effect on Span 0.02%F.S/10℃
Temperature Effect on Zero 0.03%F.S/10℃
Full Scale = 50 kg 

.02% F.S/10℃
.0002 * 50 kg = .01 kg / 10℃
              = .001 kg / 1℃
              = 1 g/ 1℃
So the CZL602X are 2.5 times more stable than the CZL635

