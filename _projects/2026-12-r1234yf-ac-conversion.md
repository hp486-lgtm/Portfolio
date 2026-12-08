---
layout: project
title: Car A/C Conversion from R-134a to R-1234yf
description: MAE 2210 thermodynamics project
technologies:
  - Thermodynamics
  - Refrigerant property tables
featured: false
image: /assets/images/r1234yf-ts-graph.jpg
imagealt: Hand-drawn T-s diagram of the R-1234yf refrigeration cycle showing states 1, 2s, 2, 3 and 4
---

For this project I redesigned a car air-conditioning system to run on R-1234yf instead of R-134a. The cooling load (6.50 kW), evaporator temperature (5 °C) and condenser temperature (50 °C) stayed the same, so the goal was to see what changes when only the refrigerant changes.

Using the R-1234yf property tables, I found all four cycle states and compared the new system to the R-134a baseline. The operating pressures barely changed, but R-1234yf absorbs 25% less heat per kg, so the system needs 34% more refrigerant flow. That means about 15% more compressor displacement, 10% more compressor power, a 9.5% lower COP, and a larger expansion valve.

[Full hand calculations (PDF)]({{ "/assets/r1234yf-ac-conversion.pdf" | relative_url }})