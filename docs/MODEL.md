# Historical Italian Hours Clock · model

[Complete reference](reference/README.md) · [Rebuild and test](reference/REBUILD.md) · [Coverage register](reference/COVERAGE.md)

Italian hours, or ore italiche, relate a time of day to sunset. Historical conventions include numbering towards 24 and choices of the bell that marks the new day. This resource times completed equal units from the calculated sunset itself, making the reset read zero.

Use the fixed-event calculation for sunset. Apply the noon model to each UTC candidate date, select the latest usable event ≤U and subtract it from U. The base hour is fixed. Never rescale the elapsed time by the length of the actual day. Never take elapsed hours modulo 24. An inverse reading needs the particular event date and location as well as the printed units.
