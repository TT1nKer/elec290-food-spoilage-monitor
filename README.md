# ELEC 290 Food Spoilage Monitor Firmware

The Arduino Uno WiFi Rev2 reports raw sensor readings while the team calibrates the alarm. **Automatic gas alarms are implemented.** In the team's current configuration:

- The MQ135 (A0) alarm is **disabled**. Its trip threshold is zero until bench calibration.
- The SGP30 TVOC alarm uses **provisional, untested** thresholds of 500 ppb to trip and 300 ppb to clear.

A high A0 reading alone cannot establish gas concentration or food condition.

## How an alarm starts and clears

The board evaluates each enabled gas channel locally. Wi-Fi carries the resulting event to the team's collector.

| Condition | Firmware behavior |
| --- | --- |
| Trip threshold is zero | Skip automatic alarms for that channel. An enabled input can still report raw readings. |
| A valid reading reaches or exceeds the trip threshold | Trigger on that single reading. The A0 channel also requires its configured warm-up interval to finish. |
| Readings stay above the lower clear threshold | Keep the alarm active. After the server acknowledges the alert, suppress repeat uploads for this excursion. |
| A valid reading reaches or falls below the clear threshold | Clear the alarm and rearm it for the next excursion. |
| A reading becomes invalid | Suppress the warning output for that channel while unavailable. Preserve its internal alarm state until a valid reading arrives. |
| Delivery fails | Retry at five-second intervals while the alarm is active, readings are valid and Wi-Fi is ready. An excursion that clears before delivery can be missed remotely. |

The proposed 30-second trigger and 60-second recovery windows are design options for bench testing. The current firmware uses single-reading transitions. The project's phone view displays raw A0 telemetry. A phone alarm indicator and push notifications are pending.

## Local buzzer

While any gas alarm is active, the buzzer pulses on and off rather than sounding continuously. The default cadence is 500 ms on and 500 ms off at 1 kHz. Set `BEEP_ON_MS`, `BEEP_OFF_MS` and `BEEP_FREQ_HZ` in the private settings to change it. Each new alarm starts with a beep. The buzzer goes silent within half a millisecond after the alarm clears.

On the Uno WiFi Rev2, a TCB2 timer interrupt generates both the tone and the cadence. Wi-Fi requests in `loop()` can block for up to about 1.5 s, but they do not stretch the beeps. The timer runs only during an alarm. `tone()` (TCB1) is used only for the one-second startup self-test, and `millis()` keeps TCB3. The cadence driver is specific to the ATmega4809. On other boards the sketch compiles, but the alarm buzzer stays silent.

## Temperature/humidity-corrected MQ135 alarm (optional)

The MQ135 resistance Rs varies with temperature and humidity as well as with gas. At 4 °C / 70 %RH it reads about 23 % higher than at 20 °C / 33 %RH, so a raw ADC threshold chosen at room temperature is off in a fridge. Once the clean-air resistance R0 is calibrated, the firmware can judge the MQ135 alarm by a corrected **gas index**:

- The gas index is 100 × R0/Rs, with both resistances corrected to the same reference conditions using a fit of the datasheet's temperature/humidity curve (coefficients from the NuclearPhoenixx/MQ135 library).
- An index of 100 matches the clean-air calibration, and the index rises with gas. A trip index of 150 means Rs fell to two thirds of its clean-air value.
- The module's load resistor cancels out of the ratio, so its value is not needed.
- Telemetry and the phone view still carry raw `mq_adc`.

To enable it:

1. Burn the sensor in. Leave the board in clean air where it will operate, for example the empty fridge, until `mq_adc` is stable.
2. Copy the serial report's `mq_adc`, `temp_C` and `rh_pct` into `MQ_R0_ADC`, `MQ_R0_TEMP_C` and `MQ_R0_RH`. Set `MQ_TRIP_ADC` and `MQ_CLEAR_ADC` to 0.
3. Set `MQ_TRIP_INDEX` and `MQ_CLEAR_INDEX` from bench tests (100 < clear < trip). The serial report then shows `mq_index`.

Compile-time checks reject inconsistent settings, such as raw and index thresholds together, a missing climate sensor or a clear level outside 100–trip. Without `MQ_R0_ADC`, the raw `MQ_TRIP_ADC` behaviour applies.

A DHT dropout does not silence the gas alarm. The firmware holds the last valid temperature and humidity. Before the first valid reading, it assumes the calibration conditions. The serial field `mq_comp` shows `live`, `held` or `calibration`.

## Configure the board

1. Open the team’s local sketch in Arduino IDE, select **Arduino Uno WiFi Rev2** and install the **WiFiNINA** library.
2. Copy `FoodSpoilageMonitor/LocalSettings.h.example` to `FoodSpoilageMonitor/LocalSettings.h`. Enter the Wi-Fi credentials, collector LAN IPv4 address, port and matching upload key in the private copy. The board sends HTTP over the local network. Use a trusted LAN.
3. Enable only the inputs confirmed on the physical board. The sketch includes an optional MQ135 A0 path and an optional SGP30 TVOC path. Final gas-sensor selection and trip values still need bench confirmation.
4. Leave trip thresholds at zero during data collection. After calibration, set either of the following, then rebuild and upload:
   - For A0: `MQ_SETTLE_MS`, then `MQ_TRIP_ADC` with a lower `MQ_CLEAR_ADC`, or the corrected index settings above.
   - For the SGP30: `TVOC_TRIP_PPB` with a lower `TVOC_CLEAR_PPB`.

Serial reports run at 9600 baud about every two seconds. With valid A0 samples and Wi-Fi available, the sketch posts raw counts (0–1023) to `/telemetry` about every ten seconds. It sends alarms to `/alert` and valid temperature/humidity readings to `/reading`. Sending `t` in the serial monitor requests a test alert independently of the thresholds.

## Verification

**Compilation:** The firmware compiles for the Uno WiFi Rev2 in both MQ135 alarm modes, raw and corrected. The image was checked to confirm that the TCB2 interrupt is linked.

**On the board:** USB serial output was observed on a Rev2 with an earlier build. These have not yet been bench-tested:

- Wi-Fi delivery with the current sketch
- The pulsed buzzer
- Alarms at measured thresholds

**Host-side tests** pass. They cover:

- Alarm triggering, clearing and rearming
- ADC upload
- The buzzer cadence while `loop()` is blocked
- The temperature/humidity correction: the same air moved from 20 °C to 4 °C changes raw ADC by about 14 %, while the gas index stays at 100 ± 1
- The DHT dropout fallback

Test thresholds are synthetic.
