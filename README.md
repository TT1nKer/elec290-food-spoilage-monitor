# ELEC 290 Food Spoilage Monitor Firmware

The Arduino Uno WiFi Rev2 can report raw sensor readings while the team calibrates the alarm. **Automatic gas alarms are implemented and currently disabled.** Both gas trip thresholds are set to zero. A high A0 reading alone cannot establish gas concentration or food condition.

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

## Configure the board

1. Open the team’s local sketch in Arduino IDE, select **Arduino Uno WiFi Rev2** and install the **WiFiNINA** library.
2. Copy `FoodSpoilageMonitor/LocalSettings.h.example` to `FoodSpoilageMonitor/LocalSettings.h`. Enter the Wi-Fi credentials, collector LAN IPv4 address, port and matching upload key in the private copy. The board sends HTTP over the local network. Use a trusted LAN.
3. Enable only the inputs confirmed on the physical board. The sketch includes an optional MQ135 A0 path and an optional SGP30 TVOC path. Final gas-sensor selection and trip values still need bench confirmation.
4. Leave trip thresholds at zero during data collection. After calibration, set `MQ_SETTLE_MS`, `MQ_TRIP_ADC` and a lower `MQ_CLEAR_ADC` for A0, or `TVOC_TRIP_PPB` and a lower `TVOC_CLEAR_PPB` for the SGP30. Rebuild and upload after changing settings.

Serial reports run at 9600 baud about every two seconds. With valid A0 samples and Wi-Fi available, the sketch posts raw counts (0–1023) to `/telemetry` about every ten seconds. It sends alarms to `/alert` and valid temperature/humidity readings to `/reading`. Sending `t` in the serial monitor requests a test alert independently of the thresholds.

## Verification

The telemetry firmware compiled for the Uno WiFi Rev2 and UNO R4 WiFi. USB serial output was observed on the Rev2. Physical-board Wi-Fi delivery with the new sketch and alarms at measured thresholds still require a bench test.

Host-side tests passed for alarm triggering, clearing, rearming and ADC upload behavior. Test thresholds are synthetic.
