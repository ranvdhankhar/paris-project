# Bonus Mission — Call the Next Meeting

## 1. Network identification

The strongest continuing network pair in the training data is **taxi 9 (Ghost) and taxi 339 (Contact)**.

Their training records show eight meetings on seven distinct dates:

- Five recurring meetings at **La Defense, 03:00**, on 12, 14, 16, 18 and 20 February 2025.
- Three additional meetings: 17 February at 04:00 in Champs-Elysees; 19 February at 04:00 in Le Marais; and 20 February at 04:00 in Le Marais.

For every meeting, both taxis have `longest_stop_min >= 10`, satisfying the assignment's meeting definition.

Taxi 426 is a strong look-alike: it met taxi 9 at La Defense at 03:00 on 2, 4, 6, 8 and 10 February. However, this sequence stops after 10 February. Taxi 9 and taxi 339 then continue the same every-two-days 03:00 La Defense pattern through 20 February, along with further encounters in other zones. The continuation into the test period supports taxi 339 as the Contact rather than taxi 426.

## 2. Directly observed network meetings in the test period

The supplied test rows directly show the following meetings between taxis 9 and 339. In each row, both taxis are in the same zone in the same clock hour and both have a longest stop of at least 10 minutes.

| Date | Hour | Zone | Taxi IDs | Evidence (row_id: longest_stop_min) |
|---|---:|---|---|---|
| 24 February 2025 | 03:00 | La Defense | 9 and 339 | Taxi 9: 29348 (20.2 min); taxi 339: 28495 (20.5 min) |
| 24 February 2025 | 05:00 | Le Marais | 9 and 339 | Taxi 9: 29119 (22.6 min); taxi 339: 30165 (20.4 min) |
| 26 February 2025 | 03:00 | La Defense | 9 and 339 | Taxi 9: 27403 (23.2 min); taxi 339: 31525 (22.1 min) |

The 24 February 05:00 Le Marais event meets the formal definition, although it is outside the dominant 03:00 La Defense pattern.

Other expected 03:00 pattern dates are only partially visible in the test file and are **not** counted as confirmed pair meetings: on 22 February only taxi 339 is observed at La Defense (row_id 27166; 36.1 min); on 28 February only taxi 9 is observed there (row_id 26893; 28.6 min); and on 2 March taxi 339 is observed there (row_id 28576; 22.4 min), while taxi 9's next-hour row is hidden. These one-sided records do not prove that both taxis met.

## 3. Predicted next-hour meeting

**Candidate row_id: 29581**

- Taxi: 9
- Current record: 2 March 2025, 02:00, Saint-Germain
- Predicted next-hour distance: **24.90 km** (XGBoost final model)
- Target hour: 2 March 2025, 03:00
- Reason for flagging it: taxi 9 and taxi 339 repeatedly met at 03:00 in La Defense every two days from 12 to 20 February. On 2 March at 03:00, the test file also contains taxi 339 at La Defense (row_id 28576; `longest_stop_min = 22.4`). This makes row_id 29581 the matching `to_predict = 1` row whose next hour aligns with the recurring meeting.

**Evidence limitation:** row_id 29581 is marked `to_predict = 1`, so taxi 9's 03:00 record is hidden. The file does not reveal taxi 9's next-hour zone or stop duration. Therefore, the 2 March meeting is an inference from the recurring pattern plus taxi 339's observed record, not a directly confirmed meeting. The predicted 24.90 km is a distance prediction; it does not prove a location or meeting by itself.

## Summary

- Ghost: **taxi 9**
- Contact: **taxi 339**
- Dominant training pattern: **La Defense at 03:00 every two days**
- Directly observed test meetings: **24 February 03:00, 24 February 05:00, and 26 February 03:00**
- Inferred next-hour meeting row: **row_id 29581**, predicted `next_hour_km = 24.90`
