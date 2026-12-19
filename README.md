# Base-case parameters for the modified IEEE 33-bus feeder

Version 1.0. Bus numbers run from 1 (PCC) to 33. Hours 0 through 23 denote the start of each one-hour interval.

* branches.csv lists the 32 radial branches, series impedance on the 10 MVA, 12.66 kV base and apparent power limits in MVA.
* devices.csv gives individual battery, CHP and PV inverter ratings. Positive battery output denotes discharge. Blank fields are unspecified or inapplicable.
* base_load.csv gives active and reactive demand by bus and hour before scenario scaling.
* base_pv.csv gives the common hourly PV profile before scenario scaling.
* settings.json gives system bases, operating limits and risk parameters. Risk scales follow the order tracking, bus voltage, PCC capacity and branch thermal limits.

The 30 joint trajectories are derived separately from [SHEERM](https://doi.org/10.5281/zenodo.13619621). This release contains only base parameters and profiles.

## Suggested citation

9527La, "Base-case parameters for the modified IEEE 33-bus feeder," GitHub, v1.0, 2026. https://github.com/9527La/pqv33/tree/v1.0
