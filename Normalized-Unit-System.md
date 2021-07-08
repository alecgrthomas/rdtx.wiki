# Normalized Unit System

The code is written in a set of normalized quantities defined in terms
of only a few free parameters – the charge to mass ratio of the particle
*q*/*m* (“q_over_m”), normalizing frequency *ω*<sub>0</sub> (“omega_0”),
the ratio of laser frequency to normalizing frequency (“rww0”) and the
ratio of the normalizing frequency to the plasma frequency (“rw0wp”).
Frequency here means angular frequency (i.e. frequency divided by 2*π*).
Using constants such as the speed of light *c*, *e* the electron charge
and *m*<sub>*e*</sub> the electron mass, normalized quantities used in
the code are shown in table
<a href="#tabcon" data-reference-type="ref" data-reference="tabcon">1</a>.
Note that *v* in the code generally stands for four-velocity
*d**x*<sup>*μ*</sup>/*d**τ* and the three-vector components are
therefore proportional to momentum and not the normal velocity
*d**x*/*d**t*.

<div class="center">

<div id="tabcon">

|       Quantity       | Symbol  |           Normalization           |
|:--------------------:|:-------:|:---------------------------------:|
|         Time         |   *t*   |        *ω*<sub>0</sub>*t*         |
|        Length        |   *x*   |      *ω*<sub>0</sub>*x*/*c*       |
|       Momentum       |   *p*   |     *p*/*m*<sub>*e*</sub>*c*      |
|      Potential       |   *A*   |     *e* *A*/*m*sub>*e*</sub>*c*   |
| Charge to Mass Ratio | *q*/*m* | (*q*/*m*)/(*e*/*m*<sub>*e*</sub>) |

Normalizations in RDTX

</div>

</div>

<span id="tabcon" label="tabcon">\[tabcon\]</span>