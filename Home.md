# RDTX Users Manual
*A. G. R. Thomas*

## Overview

The RDTX (Radiation Damped Electron Tracking '10) code is designed to
calculate radiation spectra from arbitrary electron orbits in prescribed
potential structures. Scalar and vector potentials are prescribed, with
a variety of different models, and then the particles are pushed using a
4th order Runge-Kutta integrator with a modified Lorentz-Abraham-Dirac
equation of motion. The particles do not self interact. A numerical
spectrometer then calculates the radiation output as a function of angle
and frequency in the far-field using Liénard-Wiechert potential
potentials solved with a partially analytic integration.

The use of potentials has some nice properties -- for example canonical
momentum is exactly conserved -- however, the way the equations of
motion are implemented is for ease of reading and to minimize potential
coding errors. However, it makes the tracking code rather inefficient
and slow. The spectral solver although very efficient, is still
typically slow, particularly for high resolution runs generating angular
distributions. It is therefore advisable to do low resolution tracking
code only runs before switching on the spectrometer, and it is worth
first making low resolution spectra in a single direction first as a
check that everything is working before doing a "production run".

The time step required for accurate production of a spectrum is
unfortunately not straightforward. In general, a warning will be thrown
if the next order in the Taylor expansion used in the algorithm is too
big. However, it is important to do a convergence test to ensure that
the spectrum is accurately represented, because sometimes floating point
truncation errors or finite window effects or errors due to higher order
terms result in spectral artifacts at high frequencies. The finite
window can be addressed to a certain extent by “boundary conditions” at
the endpoints to finish the radiation integral to infinity. In general,
be careful not to generate spurious radiation spectra!

The cubic interpolation term can be estimated from a finite differenced
third derivative of the function. For synchrotron motion the required
resolution to resolve a frequency of *ω*/*ω*<sub>0</sub>, where
*ω*<sub>0</sub>/*γ* is the rotation frequency, can be estimated from the
Taylor expansion of the exponent as
*ω*<sub>0</sub>*Δ**τ* ≲ (*ω*<sub>0</sub>/*γ**ω*)<sup>1/3</sup>. For
wigglerlike motion the condition is similar, but scaled by the
oscillation amplitude,
*ω*<sub>0</sub>*Δ**τ* ≲ (*c*/*ω**ρ*<sub>0</sub>)<sup>1/3</sup>, where
*ρ*<sub>0</sub> is the oscillation amplitude.