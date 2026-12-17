# Final-year engineering project ideas

Choose a question you can answer with a working demo. Before committing, collect a small sample, build the simplest comparison and record one failure. Each row gives you a first experiment and a measurable result.

| Project | First experiment | Comparison and evidence |
|---|---|---|
| Webcam hand control | Record 20 attempts to select each of three targets with a fingertip. | Compare dwell and pinch clicks using time and accidental clicks. |
| Scanned notes cleanup | Photograph ten pages twice under different lighting. Transcribe a short line per page. | Compare global and adaptive thresholding by OCR character errors. |
| Library seat counter | Use a tabletop grid and tokens as a model reading room. | Compare frame differences with fixed seat regions. Count mistakes under shadows. |
| Duplicate question finder | Label 50 question pairs from your own notes. | Compare word overlap and TF-IDF using precision among the top ten suggestions. |
| Offline attendance sync | Queue mock records in IndexedDB and disconnect during upload. | Compare plain retries with unique event IDs. Count missing and duplicate rows after reconnecting. |
| Bus arrival estimates | Record scheduled and actual times at one stop for two weeks. | Compare timetable and median delay on the last three days using mean absolute error in minutes. |
| Line-following robot | Run five laps on each of two tape layouts. | Compare on/off steering with proportional control using departures per lap and completion time. |
| Tank level monitor | Test a distance sensor above a small container at five marked levels. | Compare raw and median-filtered readings against a ruler. Report error in mm and response delay. |
| Classroom light logger | Sample a light sensor beside three desks throughout a day. | Compare a fixed switch threshold with hysteresis. Count unnecessary switches during brief shadows. |
| Model bridge deflection | Photograph a craft-stick span against a ruler under small known weights. | Compare two truss patterns using deflection per gram. Keep span and material mass fixed. |
| Cooling fin geometry | Track equal warm-water containers with and without foil fins. | Compare time to cool by five degrees across three trials. Record room temperature. |
| Campus route planner | Map 15 paths with lengths and stairs. | Compare shortest and step-free routes. Walk the suggested paths and report extra distance and missed barriers. |

## Example scope for a team of four

For offline attendance, one person builds the queue, one implements the API, one scripts interruptions and one checks the stored records. Swap roles for review. Start with 100 synthetic events and replay every fifth event twice. The expected final count is 100 unique IDs. Check the actual IDs too, since a missing record and a duplicate can cancel out in the count.

Keep a log with the date, change, input, expected result, observed result and next test. Include a failed trial in your viva.

Browse [more engineering project examples at PhDProject.in](https://www.phdproject.in/projects/).
