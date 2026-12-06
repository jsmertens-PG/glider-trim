# Glider trim

A phone-first web app for checking and trimming paraglider lines:
measure A and B lines (laser + ParaFly24 or by hand), see the angle of attack across the span
relative to factory, symmetry left vs right, and plan riser loops. One-page PDF report per check.

- App: https://jsmertens-pg.github.io/glider-trim/
- Data: `trim.json` on the `trim-data` branch (public reference data), synced live between devices.
- Built-in factory data: Ozone Lyght, Photon, Alpina 5, Delta 5, Zeolite GT.

AoA = (factory A − B) − (measured A − B), lines + risers at 5 daN; + = faster.
