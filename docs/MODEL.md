# Reading the Historical Italian Hours Clock

The display begins at 00:00 IT at sunset and counts ordinary hours and minutes, with optional seconds. At the next computed sunset it resets to zero. The interval between sunsets varies, so the hour count is not clamped to 23.

If sunset was at 18:30, 21:00 is 02:30 IT. At 06:30 the following morning the reading is 12:00 IT, provided no later sunset has occurred.

## Calculation

Use the annual equation of time, solar declination, coordinates and a 0.833-degree horizon correction to find sunset. The timer checks the next unit, a new sunset and the UTC midnight when the oldest eligible sunset leaves the search window.

## Limits

Requires valid latitude and longitude. Missing solar crossings produce N/A. Invalid input fails. The solar event is approximate, not an independently observed historical sunset. Civil timezone and daylight saving do not change it. The solar model assumes an idealised sea-level horizon and standard depression. Local terrain and weather are not modelled.

## Background

Sunset-origin Italian hours were historically used in parts of Europe. Some historical conventions and instruments expressed the boundary differently. This resource implements zero-based elapsed time.

The model is implemented in [clock.hpp](../src/clock.hpp) and checked separately in [reference.hpp](../tests/reference.hpp).
