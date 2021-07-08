# Numerical methods

## Numerical Spectrometer

[2] The spectral intensity of radiation emitted by a number
*N*<sub>*P*</sub> of accelerating point charges, with the *j*th particle
at position **r**<sub>*j*</sub> and with normalized velocity
**β**<sub>*j*</sub> = **v**<sub>*j*</sub>/*c*, can be expressed, in the
far-field, as:
$$\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0e^2c}{16\\pi^3}\\omega^2\\Bigg\|{\\int\_{-\\infty}^{\\infty}\\sum\_{j=1}^{N_P}
\\mathbf{\\hat{s}}\\times\\mathbf{\\beta}\_je^{i\\omega (t -\\mathbf{\\hat{s}}\\cdot \\mathbf{r}\_j/c)}}dt\\Bigg\|^2\\;,
\\label{spec:Jackson}$$
where the unit vector **ŝ** is in the direction of observation, at a
distance far compared with the scale of the emission region. This can be
written alternatively in terms of proper time, *τ*:
$$\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0e^2c}{16\\pi^3}\\omega^2\\Bigg\|\\sum\_{j=1}^{N_P}{\\int\_{-\\infty}^{\\infty}\\mathbf{\\hat{s}}\\times\\mathbf{v}\_je^{i\\kappa\_\\alpha x_j^\\alpha}}d\\tau\\Bigg\|^2\\;,
\\label{spec:Jackson_proper}$$
where the four-wave-vector *κ*<sub>*α*</sub> = *ω*{1, **ŝ**/*c*}, and
**v**<sub>*j*</sub> is the momentum part of the *j*th particle’s
four-velocity defined as:
$$v_j^\\alpha=\\frac{dx_j^\\alpha}{d\\tau}\\;.$$
One of the advantages of using proper time rather than ‘laboratory’ time
for numerical calculations is that for a uniform step finite
differencing scheme, the time resolution is effectively adaptive; as the
particle gains inertia and is therefore accelerated at a decreased rate
for a similar force, the *laboratory* time step-size increases. To
numerically integrate the equations of motions for charged particles,
both *x*<sup>*α*</sup> and **v** have to be recorded at a number of
discrete points. To then perform the spectral integration numerically, a
‘zeroth order’ model would be to reduce equation
<a href="#spec:Jackson_proper" data-reference-type="ref" data-reference="spec:Jackson_proper">[spec:Jackson_proper]</a>
to a summation over finite differenced points:
$$\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0e^2c}{16\\pi^3}\\omega^2\\Bigg\|{\\sum\_{j=1}^{N_P}\\sum\_{n=0}^{N\_\\tau}\\mathbf{\\hat{s}}\\times \\mathbf{v}\_j^ne^{i\\kappa\_\\alpha x_j^{\\alpha,n}}}\\Delta\\tau\\Bigg\|^2\\;.
\\label{spec:Jackson_proper_diff}$$
The problem with this method is that frequencies higher than half the
sampling rate are aliased to lower frequencies, and therefore an upper
limit is put on the maximum frequency that can be effectively resolved
to  ∼ 1/*Δ**τ* . For attempts to simulate high energy photons from laser
interactions, this can be computationally prohibitive. However, the
motion of the particles which lead to such high-energy photons generally
consists of changes on timescales much larger than the radiation
frequencies produced. Hence, a different approach is taken, which is to
assume that the motion of a particle between time-steps can be
approximated by an interpolating function. The spectral integral can be
expressed as a summation over analytic integrals between each time-step:
$$\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0e^2c}{16\\pi^3}\\omega^2\\Bigg\|{\\sum\_{j=1}^{N_P}\\sum\_{n=0}^{N\_\\tau}\\mathbf{\\hat{s}}\\times
 \\int\_{\\tau_n-\\Delta\\tau/2}^{\\tau_n+\\Delta\\tau/2}\\mathbf{v}\_j(\\tau)e^{i\\kappa\_\\alpha x_j^{\\alpha}(\\tau)}}d\\tau\\Bigg\|^2
 \\;.
\\label{spec:Jackson_proper_diff_proper}$$
Here, the notation used is that Greek character sub/super-scripts
represents components of 4-vector quantities, subscript Roman characters
denote either particle number, *j*, or (proper) time-step, *n*, and bold
font represents 3-vector quantities. Proper time is discretized into
steps of size *Δ**τ*. An exact analytic solution can then be employed to
calculate the sub-integral between time-steps, using an interpolating
function for **v**<sub>*j*</sub> and *x*<sub>*j*</sub><sup>*α*</sup>
between discrete time steps. This requires a solution to the classic
problem of the integration of a rapidly varying function, similar to the
method first described by Filon , but in this case the exponent is not a
linear function of the independent variable. A quadratic interpolation
for *x*<sup>*α*</sup> can accurately model both linear and harmonic
accelerations, and a linear interpolation for the velocity four-vector
is consistent. Thus, the four-velocity and four-displacement at a time
*τ* − *τ*<sub>*n*</sub> are approximated by:
$$\\begin{aligned}
x^\\alpha(\\tau)&=&x^\\alpha\_{0n}+x^{\\alpha}\_{1n}{(\\tau-\\tau_n)}+x^\\alpha\_{2n}{(\\tau-\\tau_n)}^2\\;,
\\nonumber\\\\
\\mathbf{v}\_j(\\tau)&=&\\mathbf{v}\_{0j,n}+\\mathbf{v}\_{1j,n}{(\\tau-\\tau_n)}\\;,\\end{aligned}$$
where
*x*<sub>0*n*</sub><sup>*α*</sup> = *x*<sup>*α*</sup>(*τ*<sub>*n*</sub>),
**v**<sub>0*j*, *n*</sub> = **v**<sub>*j*</sub>(*τ*<sub>*n*</sub>), and
**v**<sub>1*j*, *n*</sub>, *x*<sub>1*n*</sub><sup>*α*</sup> and
*x*<sub>2*n*</sub><sup>*α*</sup> are interpolation coefficients. Each
integral over time in equation
<a href="#spec:Jackson_proper_diff_proper" data-reference-type="ref" data-reference="spec:Jackson_proper_diff_proper">[spec:Jackson_proper_diff_proper]</a>
can then be broken up into a series of *analytic integrals* between time
steps from *τ* = *n**Δ**τ* to *τ* = (*n*+1)*Δ**τ*:
$$\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0e^2c}{16\\pi^3}\\omega^2\\Bigg\|\\sum\_{j=1}^{N_P}\\sum\_{n=0}^{N\_\\tau}\\mathbf{\\hat{s}}\\times
\\tilde{\\mathcal{I}}\_{j,n}(\\omega)\\Bigg\|^2
 \\;,$$
where, with quadratic interpolation:
$$\\begin{aligned}
\\tilde{\\mathcal{I}}\_{j,n}(\\pm\\omega)=\\int\_{\\tau_n-\\Delta \\tau/2}^{\\tau_n+\\Delta \\tau/2}
\\left(\\mathbf{v}\_{0j,n}+\\mathbf{v}\_{1j,n}{\[\\tau-\\tau_n\]}\\right)
e^{\\pm i\\kappa\_\\alpha (x^\\alpha\_{0j,n}+x^{\\alpha}\_{1j,n}{\[\\tau-\\tau_n\]}+x^\\alpha\_{2j,n}{\[\\tau-\\tau_n\]}^2)}
d\\tau\\;,\\end{aligned}$$
and the space and velocity fourvectors are assumed real so that
$\\tilde{\\mathcal{I}}\_{j,n}^{\\ast}(\\omega)=\\tilde{\\mathcal{I}}\_{j,n}(-\\omega)$.
A change of variables in the integral leads to:
$$\\begin{aligned}
\\tilde{\\mathcal{I}}\_{j,n}(\\pm\\omega)&=& e^{\\pm i\\kappa\_\\alpha x^\\alpha\_{0j,n}}
\\int\_{-\\Delta \\tau/2}^{\\Delta \\tau/2}
\\left(\\mathbf{v}\_{0j,n}+\\mathbf{v}\_{1j,n}{\\tau}\\right)
e^{\\pm i\\kappa\_\\alpha x^{\\alpha}\_{1j,n}{\\tau}}
e^{\\pm i\\kappa\_\\alpha x^\\alpha\_{2j,n}{\\tau}^2}
d\\tau\\;.\\end{aligned}$$
If each particle trajectory is accurately described by the interpolation
function between grid-points, then the total integral is exactly solved.
This is the key difference which allows calculation of the spectrum to
far beyond the Nyquist frequency corresponding to the time step between
known position and moment values. The integral with respect to *τ*,
${\\mathcal{I}}\_{j,n}(\\omega)=\\exp(-{ i\\kappa\_\\alpha x^\\alpha\_{0j,n}})\\tilde{\\mathcal{I}}\_{j,n}(\\omega)$,
can be split into real and imaginary parts:
$$\\begin{aligned}
\\Re\\left({\\mathcal{I}}\_{j,n}\\right)&=&
\\int\_{-\\Delta \\tau/2}^{\\Delta \\tau/2}
\\left(\\mathbf{v}\_{0j,n}+\\mathbf{v}\_{1j,n}{\\tau}\\right)
\\cos\\left(\\kappa\_\\alpha x^{\\alpha}\_{1j,n}{\\tau}+\\kappa\_\\alpha x^\\alpha\_{2j,n}{\\tau}^2\\right)
d\\tau\\;,\\\\
\\Im\\left({\\mathcal{I}}\_{j,n}\\right)&=&
\\pm\\int\_{-\\Delta \\tau/2}^{\\Delta \\tau/2}
\\left(\\mathbf{v}\_{0j,n}+\\mathbf{v}\_{1j,n}{\\tau}\\right)
\\sin\\left(\\kappa\_\\alpha x^{\\alpha}\_{1j,n}{\\tau}+\\kappa\_\\alpha x^\\alpha\_{2j,n}{\\tau}^2\\right)
d\\tau\\;.\\end{aligned}$$
It can be shown that these integrals have the solutions:
$$\\begin{aligned}
\\Re\\left({\\mathcal{I}}\_{j,n}\\right)&=&
\\frac{1}{4{\\chi\_{2j,n}}}
\\left\\{
\\begin{array}{l l}
&\\mathbf{\\Psi}\_+\\left\[C(\\Theta\_+)-C(\\Theta\_-)\\right\]\\\\
+&\\mathbf{\\Psi}\_-\\left\[S(\\Theta\_+)-S(\\Theta\_-)\\right\]\\\\
+&2\\mathbf{v}\_{1j,n}\\left\[\\sin\\Phi\_+-\\sin\\Phi\_-\\right\]
\\end{array}
\\right\\}
\\;,
\\label{fresnel1}
\\\\
\\Im\\left({\\mathcal{I}}\_{j,n}\\right)&=&
\\pm\\frac{1}{4{\\chi\_{2j,n}}}
\\left\\{
\\begin{array}{l l}
&\\mathbf{\\Psi}\_+\\left\[S(\\Theta\_+)-S(\\Theta\_-)\\right\]\\\\
-&\\mathbf{\\Psi}\_-\\left\[C(\\Theta\_+)-C(\\Theta\_-)\\right\]\\\\
-&2\\mathbf{v}\_{1j,n}\\left\[\\cos\\Phi\_+-\\cos\\Phi\_-\\right\]
\\end{array}
\\right\\}
\\;,
\\label{fresnel2}\\end{aligned}$$
where *C*(*x*) and *S*(*x*) are the Fresnel integrals,  
*C*(*x*) = ∫<sub>0</sub><sup>*x*</sup>cos (*π**t*<sup>2</sup>/2)*d**t*
and
*S*(*x*) = ∫<sub>0</sub><sup>*x*</sup>sin (*π**t*<sup>2</sup>/2)*d**t*,
and:
$$\\begin{aligned}
\\Theta\_\\pm &=& \\frac{\\chi\_{1j,n}\\pm\\chi\_{2j,n}\\Delta\\tau}{\\sqrt{2\\pi\\chi\_{2j,n}}}\\;,\\\\
\\mathbf{\\Psi}\_+ &=& \\sqrt{\\frac{2\\pi}{\\chi\_{2j,n}}}\\left(2{\\chi\_{2j,n}} \\mathbf{v}\_{0j,n}-\\chi\_{1j,n}\\mathbf{v}\_{1j,n}\\right)
\\cos\\left(\\frac{{\\chi\_{1j,n}}^2}{4\\chi\_{2j,n}}\\right)\\;,\\\\
\\mathbf{\\Psi}\_- &=& \\sqrt{\\frac{2\\pi}{\\chi\_{2j,n}}}\\left(2{\\chi\_{2j,n}} \\mathbf{v}\_{0j,n}-\\chi\_{1j,n}\\mathbf{v}\_{1j,n}\\right)
\\sin\\left(\\frac{{\\chi\_{1j,n}}^2}{4\\chi\_{2j,n}}\\right)\\;,\\\\
\\Phi\_\\pm &=& \\frac{\\Delta\\tau^2}{4}\\chi\_{2j,n}\\pm\\frac{\\Delta\\tau}{2}\\chi\_{1j,n}\\;,\\\\
\\chi\_{1j,n} &=& \\kappa\_\\alpha x^{\\alpha}\_{1j,n}\\;,\\\\
\\chi\_{2j,n} &=& \\kappa\_\\alpha x^{\\alpha}\_{2j,n}\\;.\\end{aligned}$$
Here, the Fresnel integrals are solved numerically by using the power
series and continued fraction expressions in *Numerical Recipes in C++*
. Although the benefit gained in using less time steps by this method
far outweighs the cost of calculating these functions, this is a
computationally expensive process, and if the use of Fresnel integrals
can be avoided it would be beneficial. If the second exponent in the
integral is small, it is appropriate to Taylor expand the exponential
function and truncate at order *τ*<sup>2</sup>, hence:
$$\\begin{aligned}
{\\mathcal{I}}\_{j,n}(\\pm\\omega)&=& %e^{\\pm i\\kappa\_\\alpha x^\\alpha\_{0j,n}}
\\int\_{-\\Delta \\tau/2}^{\\Delta \\tau/2}
\\left(\\mathbf{v}\_{0j,n}+\\mathbf{v}\_{1j,n}{\\tau}\\right)
e^{\\pm i\\kappa\_\\alpha x^{\\alpha}\_{1j,n}{\\tau}}
\\left(1\\pm i\\kappa\_\\alpha x^\\alpha\_{2j,n}{\\tau}^2+\\dots\\right)
d\\tau\\;.
\\nonumber\\\\
&\\simeq&%e^{\\pm i\\kappa\_\\alpha x^\\alpha\_{0j,n}}
\\int\_{-\\Delta \\tau/2}^{\\Delta \\tau/2}
\\left(\\mathbf{v}\_{0j,n}+\\mathbf{v}\_{1j,n}{\\tau}\\pm i\\chi\_{2j,n}\\mathbf{v}\_{0j,n}{\\tau}^2\\right)
e^{\\pm i\\chi\_{1j,n}{\\tau}}
d\\tau\\;.\\end{aligned}$$
The integrals when *x*<sub>2*j*, *n*</sub><sup>*α*</sup>*τ*<sup>2</sup>
is small are:
$$\\begin{aligned}
\\Re\\left({\\mathcal{I}}\_{j,n}\\right)&=&
\\mathbf{v}\_{0j,n}
{\\mathcal{I}}\_{0j,n}
\\;,
\\label{realfirstorder}
\\\\
\\Im\\left({\\mathcal{I}}\_{j,n}\\right)&=&
\\mathbf{v}\_{1j,n}
{\\mathcal{I}}\_{1j,n}
\\pm \\chi\_{2j,n}\\mathbf{v}\_{0j,n}
{\\mathcal{I}}\_{2j,n}
\\;,\\end{aligned}$$
where:
$$\\begin{aligned}
{\\mathcal{I}}\_{0j,n}&=&{\\rm sinc}\\left(\\frac{\\chi\_{1j,n}\\Delta\\tau}{2}\\right)\\Delta\\tau\\;,
\\\\
{\\mathcal{I}}\_{1j,n}&=& \\frac{\\Delta\\tau}{\\chi\_{1j,n}}\\left\[
{\\rm sinc}\\left(\\frac{\\chi\_{1j,n}\\Delta\\tau}{2}\\right)
- \\cos\\left(\\frac{\\chi\_{1j,n}\\Delta\\tau}{2}\\right)
\\right\]\\;,\\\\
{\\mathcal{I}}\_{2j,n}&=&%\\frac{2\\Delta\\tau}{(\\kappa\_\\alpha x^{\\alpha}\_{1j,n})^2}
%\\left\[\\cos\\left(\\kappa\_\\alpha x^{\\alpha}\_{1j,n}\\frac{\\Delta\\tau}{2}\\right)
%-{\\rm sinc}\\left(\\kappa\_\\alpha x^{\\alpha}\_{1j,n}\\frac{\\Delta\\tau}{2}\\right)\\right\]
\\frac{\\Delta\\tau^3}{4}{\\rm sinc}\\left(\\frac{\\chi\_{1j,n}\\Delta\\tau}{2}\\right)
-\\frac{2}{\\chi\_{1j,n}}{\\mathcal{I}}\_{1j,n}
\\;,\\end{aligned}$$
where ${\\rm sinc}(x)$ is the unnormalized cardinal sine function,
${\\rm sinc}(x)=\\sin(x)/x$. The Taylor expanded solution for the
integral ℐ<sub>*j*, *n*</sub> is significantly faster to solve than the
Fresnel integral expressions, so a condition statement can switch
between solutions depending on the size of
*χ*<sub>2*j*, *n*</sub>*Δ**τ*<sup>2</sup>. For practical purposes, the
expansion solution is necessary because the exact solution, when
numerically solved, diverges for small
*χ*<sub>2*j*, *n*</sub>*Δ**τ*<sup>2</sup> due to floating point
truncation error, the accuracy of the trigonometric functions and the
inverse *χ*<sub>2*j*, *n*</sub>*Δ**τ*<sup>2</sup> relationship. Some
threshold value, *T*, for *χ*<sub>2*j*, *n*</sub>*Δ**τ*<sup>2</sup> can
be used to choose between the two models. This must be between 1 and 0,
as the Taylor expansion is only valid for
*χ*<sub>2*j*, *n*</sub>*Δ**τ*<sup>2</sup> \< 1. For values less than the
threshold, *χ*<sub>2*j*, *n*</sub>*Δ**τ*<sup>2</sup> \< *T*, the Taylor
expansion solution is used and for values greater than threshold,
*χ*<sub>2*j*, *n*</sub>*Δ**τ*<sup>2</sup> \> *T*, the exact solution is
used. In addition, *long double* precision floating point numbers are
necessary for sufficiently accurate calculation of the functions. A good
threshold value is *T* = 10<sup>−3</sup>, as a balance between the
accuracy of the solution and the speed of the algorithm.

Figure
<a href="#figure1" data-reference-type="ref" data-reference="figure1">1</a>
shows calculations of integral ℐ<sub>*j*, *n*</sub> for *d**τ* = 1,
*v*<sub>0*j*, *n*</sub> = 1, *v*<sub>1*j*, *n*</sub> = 2,
*χ*<sub>1*j*, *n*</sub> = 1 and varying *χ*<sub>2*j*, *n*</sub>. (a)
Calculation of integral using Fresnel integral form. (b) Calculation
using Taylor series expansion form of integral. (c) Calculation using
finite differenced integral with 10<sup>7</sup> steps and Simpson’s
rule. It is clear in this specific example that the Fresnel integral
solution is correct for all but the smallest values of
*χ*<sub>2*j*, *n*</sub>. For these values, since the equations
<a href="#fresnel1" data-reference-type="ref" data-reference="fresnel1">[fresnel1]</a>
and
<a href="#fresnel2" data-reference-type="ref" data-reference="fresnel2">[fresnel2]</a>
involve the subtraction of large terms and division by
*χ*<sub>2*j*, *n*</sub>, the truncation errors are amplified to
significant values. The Taylor expanded solution does not contain a term
1/*χ*<sub>2*j*, *n*</sub>, and therefore approaches the correct result
for *χ*<sub>2*j*, *n*</sub> ≪ 1.

<div class="center">

<figure>
<embed src="fig1.pdf" id="figure1" style="width:5in" /><figcaption aria-hidden="true">Various model calculations of integral <span class="math inline">ℐ<sub><em>j</em>, <em>n</em></sub></span> for <span class="math inline"><em>d</em><em>τ</em> = 1</span>, <span class="math inline"><em>v</em><sub>0<em>j</em>, <em>n</em></sub> = 1</span>, <span class="math inline"><em>v</em><sub>1<em>j</em>, <em>n</em></sub> = 2</span>, <span class="math inline"><em>χ</em><sub>1<em>j</em>, <em>n</em></sub> = 1</span> and varying <span class="math inline"><em>χ</em><sub>2<em>j</em>, <em>n</em></sub></span>. (a) Calculation of integral using fresnel integral form. (b) Calculation using Taylor series expansion form of integral. (c) Calculation using finite differenced integral with <span class="math inline">10<sup>7</sup></span> steps and Simpson’s rule.</figcaption>
</figure>

</div>

The radiated spectral intensity is then given by:
$$\\begin{aligned}
\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0e^2c}{16\\pi^3}\\omega^2\\left\\{
\\begin{array}{l l}
\\left\[\\sum\_{j=1}^{N_P}\\sum\_{n=0}^{N\_\\tau}\\mathbf{\\hat{s}}\\times\\left(
\\Re\\left({\\mathcal{I}}\_{j,n}\\right)\\cos({\\kappa\_\\alpha x^\\alpha\_{0j,n}})-\\Im\\left({\\mathcal{I}}\_{j,n}\\right)\\sin({\\kappa\_\\alpha x^\\alpha\_{0j,n}})\\right)\\right\]^2\\\\
+\\left\[\\sum\_{j=1}^{N_P}\\sum\_{n=0}^{N\_\\tau}\\mathbf{\\hat{s}}\\times\\left(
\\Im\\left({\\mathcal{I}}\_{j,n}\\right)\\cos({\\kappa\_\\alpha x^\\alpha\_{0j,n}})+\\Re\\left({\\mathcal{I}}\_{j,n}\\right)\\sin({\\kappa\_\\alpha x^\\alpha\_{0j,n}})\\right)\\right\]^2\\\\
\\end{array}
\\right\\} \\;.\\end{aligned}$$
The radiation would normally be considered in a spherical polar
coordinate system, {*r*, *θ*, *ϕ*}, where *θ* is the azimuth and *ϕ* is
the polar angle. For simplicity, a cartesian coordinate system,
*x*, *y*, *z*, can be chosen such that the radiation is calculated at an
angle *θ* with respect to the *z* axis in the *y* − *z* plane. To
observe radiation in a particular direction in *ϕ*, the coordinate
system can be rotated about the *z* axis. Defining *x*, *y*, *z*
components of combinations of integrals ℐ<sub>*j*, *n*</sub>:
$$\\begin{aligned}
 \\Re\\left(S\_{x,y,z}\\right)&=&\\left\\{\\sum\_{j=1}^{N_P}\\sum\_{n=0}^{N\_\\tau}\\left(\\Re\\left({\\mathcal{I}}\_{j,n}\\right)\\cos({\\kappa\_\\alpha x^\\alpha\_{0j,n}})-\\Im\\left({\\mathcal{I}}\_{j,n}\\right)\\sin({\\kappa\_\\alpha x^\\alpha\_{0j,n}})\\right)\\right\\}\_{x,y,z}\\;,\\\\
 \\Im\\left(S\_{x,y,z}\\right)&=&\\left\\{\\sum\_{j=1}^{N_P}\\sum\_{n=0}^{N\_\\tau}\\left(\\Im\\left({\\mathcal{I}}\_{j,n}\\right)\\cos({\\kappa\_\\alpha x^\\alpha\_{0j,n}})+\\Re\\left({\\mathcal{I}}\_{j,n}\\right)\\sin({\\kappa\_\\alpha x^\\alpha\_{0j,n}})\\right)\\right\\}\_{x,y,z}\\;,
 \\end{aligned}$$
the radiated spectral intensity is:
$$\\begin{aligned}
\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0e^2c}{16\\pi^3}\\omega^2\\left\\{
\\begin{array}{l l}
 \\Re\\left(S_x\\right)^2+ \\Im\\left(S_x\\right)^2\\\\
+\\left(\\Re\\left(S_y\\right)\\cos\\theta- \\Re\\left(S_z\\right)\\sin\\theta\\right)^2\\\\
+\\left(\\Im\\left(S_y\\right)\\cos\\theta- \\Im\\left(S_z\\right)\\sin\\theta\\right)^2
 \\end{array}
\\right\\} \\;.\\end{aligned}$$

### Macroparticle Model

Typically it is not possible to represent the total number of particles
in the bunch for coherent addition of radiation. However, representing
the bunch charge by fewer macroparticles with larger charge would result
in a unrealistic coherent addition for short wavelengths. One way to
deal with this is to represent a cloud of particles, similar to the
particle-in-cell method. This then introduces a shape factor for the
bunch, which simulates coherent addition for longer wavelengths but
damps coherent addition for short wavelengths. The spectral intensity
integral, Equation
<a href="#spec:Jackson_proper" data-reference-type="ref" data-reference="spec:Jackson_proper">[spec:Jackson_proper]</a>,
for finite macroparticles representing bunches of *N*<sub>*B*</sub>
particles, with an identical charge density function
*ρ*(**x**−**x**<sub>*j*</sub>), is:
$$\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0c}{16\\pi^3}\\omega^2\\tilde{\\rho}(\\mathbf{k})^2\\Bigg\|\\sum\_{j=1}^{N_P}{\\int\_{-\\infty}^{\\infty}\\mathbf{\\hat{s}}\\times\\mathbf{v}\_je^{i\\kappa\_\\alpha x_j^\\alpha}}d\\tau\\Bigg\|^2\\;,$$
where *ρ̃*(**k**) is the Fourier transform of *ρ*(**x**) with respect to
**k** = *ω***ŝ**/*c*. For a suitable charge density distribution, the
radiation intensity will be multiplied by a factor
*ρ̃*(**k**)<sup>2</sup>, which for sufficiently low frequencies will be
equal to *e*<sup>2</sup>*N*<sub>*B*</sub><sup>2</sup>, i.e., coherent
addition, as expected. For high frequencies, this factor will tend to
zero for a smooth function, whereas it should tend to
*e*<sup>2</sup>*N*<sub>*B*</sub> for a collection of point particles,
i.e. incoherent addition of radiation, due to the distribution function
actually being a collection of Dirac delta functions. To try to
incorporate this behavior, an ad hoc multiplying factor,
*e*<sup>2</sup>\[*S*(**k**)<sup>2</sup>*N*<sub>*B*</sub><sup>2</sup>+(1−*S*(**k**)<sup>2</sup>)*N*<sub>*B*</sub>\],
can be introduced in the place of *ρ̃*(**k**)<sup>2</sup>, where
*S*(**k**)*N*<sub>*B*</sub>*e* = *ρ̃*(**k**). This factor will smoothly
vary between coherent and incoherent radiation regimes, and will do so
in a manner that reflects the inter-particle spacing relative to the
radiation wavelength, despite not being a rigorous derivation. The only
important remaining consideration is to ensure to choose a shape
function that does not artificially boost the spectral power at high
frequencies, as a rectangular function would do, for example. A natural
choice of bunch shape is a spherically symmetric, radially gaussian
bunch,
*ρ*(*r*) = *ρ*<sub>0</sub>exp (−*r*<sup>2</sup>/*r*<sub>0</sub><sup>2</sup>),
where $r_0=(eN_B/\\rho_0)^{1/3}/\\sqrt{\\pi}$. The corresponding shape
factor, *S*(*ω*/*c*) can be shown to be
*S*(*ω*/*c*) = exp (−*ω*<sup>2</sup>*r*<sub>0</sub><sup>2</sup>/4*c*<sup>2</sup>).
Micro-bunching of electrons, as in a free electron laser (FEL), will
evidently be precluded by this model for the particles, and hence
radiation power calculations will be in general conservative.

### Coordinate System for Radiation

<div class="center">

<figure>
<embed src="figure2.pdf" id="scheme" style="width:3.2in" /><figcaption aria-hidden="true">(color online) Schematic of the coordinate system for collecting radiation. <span class="math inline"><strong>ŝ</strong></span> is the observation direction.</figcaption>
</figure>

</div>

Radiation is calculated in a spherical polar coordinate system, with
polar angle *θ*, measured with respect to the *z* axis (propagation
direction) in the *z* − *y* plane and azimuth angle *ϕ* measured around
the *z*-axis. To change *ϕ*, the laser polarization can be rotated. The
radiation emitted can be split into two orthogonal polarizations,
$\\bf u\_\\perp$ and $\\bf u\_\\parallel$, both perpendicular to the
observation direction, but with $\\bf u\_\\perp$ being parallel to the
*x* axis (i.e. perpendicular to the plane of observation). The
coordinate system is shown in Figure
<a href="#scheme" data-reference-type="ref" data-reference="scheme">2</a>.

### Endpoints of integration

One of the natural limitations of a numerical integration is that the
integral is over a finite time duration, and this will be reflected in
the spectrum; the spectrum will be convolved with a rectangle function
representing the finite time window. In certain situations this can
introduce fictitious spectral features.

If the acceleration of the particle at the start/end of the simulation
is negligible, we may assume the particle passes into the past/future
with constant velocity. An example of this situation is calculating a
relativistic particle interacting with a laser pulse, being at constant
velocity before and after the interaction. In this case we can add the
integrals to infinity to the numerical integration over the finite time
duration. In other words, we modify equation
<a href="#spec:Jackson_proper_diff_proper" data-reference-type="ref" data-reference="spec:Jackson_proper_diff_proper">[spec:Jackson_proper_diff_proper]</a>
to be:
$$\\frac{d^2I}{d\\omega d\\Omega}=\\frac{\\mu_0e^2c}{16\\pi^3}\\omega^2\\Bigg\|{\\sum\_{j=1}^{N_P}
\\mathbf{\\hat{s}}\\times\\left(
\\begin{array}{l}
\\sum\_{n=0}^{N\_\\tau}
 \\int\_{\\tau_n-\\Delta\\tau/2}^{\\tau_n+\\Delta\\tau/2}\\mathbf{v}\_j(\\tau)e^{i\\kappa\_\\alpha x_j^{\\alpha}(\\tau)}d\\tau\\\\
 +
 \\int\_{-\\infty}^{0}\\mathbf{v}\_j(0)e^{i\\kappa\_\\alpha x_j^{\\alpha}(\\tau)}d\\tau\\\\
 +\\int\_{N\_\\tau\\Delta\\tau}^{\\infty}\\mathbf{v}\_j(N\_\\tau\\Delta\\tau)e^{i\\kappa\_\\alpha x_j^{\\alpha}(\\tau)}d\\tau
\\end{array}
\\right)}\\Bigg\|^2
 \\;.$$

If it is not a good approximation that the velocity of the particle is
constant at the ends so that the above method cannot be used, we can at
least damp high frequency components using a filter. The filter used
here basically applies a gaussian amplitude modulation *f* at the
endpoints, of the form:
$$f =\\left\\{
\\begin{array}{ll}
\\exp\\left\[-\\left(\\frac{\\tau-\\tau\_{max}+3\\tau\_{d2}}{\\tau\_{d2}}\\right)^2\\right\]&,\\tau>\\tau\_{max}-3\\tau\_{d2}\\\\
1&,3\\tau\_{d1}\\leq\\tau\\leq\\tau\_{max}-3\\tau\_{d2}\\\\
\\exp\\left\[-\\left(\\frac{3\\tau\_{d1}-\\tau}{\\tau\_{d1}}\\right)^2\\right\]&,\\tau\< 3\\tau\_{d1}
\\end{array}
\\right.$$
where *τ*<sub>*d*1</sub> and *τ*<sub>*d*2</sub> are the characteristic
widths of the filter at the endpoints.

## Particle Tracker and Field Model

The particle trajectories are calculated in the presence of
four-potentials,
*A*<sup>*μ*</sup> = {*A*<sup>0</sup> = *ϕ*/*c*, *A*<sup>1</sup>, *A*<sup>2</sup>, *A*<sup>3</sup>}
with no interaction between electrons.

### Equations of motion

The radiation reaction force, according to the Lorentz-Abraham-Dirac
model, is a source of much controversy precisely because it is a third
order differential equation, which allows for self-accelerating
solutions that do not conserve energy, for example. Various authors have
reformulated the equation to eliminate the third order term (See Sokolov
, Hammond and references within). These are generally identical to first
order in *τ*<sub>0</sub> (and are therefore basically all equivalent to
the Landau-Lifshitz form of the radiation reaction force ), but are
otherwise not identical. The modified force can be written in the form :
$$\\frac{d}{d\\tau}v^{\\mu}=-\\frac{e}{m_e}\\left\[F^{\\mu\\nu}v\_{\\nu}
-\\tau_0P^{\\mu\\alpha}\\frac{d}{d\\tau}\\left(F\_{\\alpha}^{\\nu}v\_{\\nu}\\right)\\right\]\\;.
\\label{PLAD}$$
where
*P*<sup>*μ**α*</sup> = *η*<sup>*μ**α*</sup> + *v*<sup>*μ*</sup>*v*<sup>*α*</sup>/*c*<sup>2</sup>
and *η*<sup>*μ**ν*</sup> is the Minkowski metric tensor with trace -2.
In Ref. , several examples were given, which show that the solutions of
the Lorentz-Abraham-Dirac model and equation
<a href="#PLAD" data-reference-type="ref" data-reference="PLAD">[PLAD]</a>
are identical in the classical regime.

It is well known , that the classical description of an electron
radiating in a strong electromagnetic field overestimates the total
emitted power. It is connected with the fact that in the quantum
description the emitted photon energy may not exceed the electron
energy, whereas the classical approach does not have such a restriction.
This effect can be approximately taken into account by introducing a
function *g*(*χ*<sub>*e*</sub>) into the expression for the total power
of emitted radiation . *g*(*χ*<sub>*e*</sub>) enters the equation of
motion by modifying the expression for the radiation reaction force as:
$$\\frac{d}{d\\tau}v^{\\mu}=-\\frac{e}{m_e}F\_\\alpha^{\\nu}v\_{\\nu}\\left\[\\eta^{\\alpha\\mu}-g(\\chi_e)\\tau_0\\frac{e}{m_ec^2}v\_{\\nu}v^\\mu F^{\\alpha\\nu}\\right\]\\;,
\\label{PLADdamped3}$$
The strong damping parameter *ψ* can be modified to include this quantum
effect to obtain a parameter
*ψ*<sub>*Q*</sub> = ⟨*g*(*χ*<sub>*e*</sub>)⟩*ψ*, where
⟨*g*(*χ*<sub>*e*</sub>)⟩ is the time average of the *g* factor. To do
this, we make use of a polynomial fraction fit to data for
*g*(*χ*<sub>*e*</sub>) given in Ref :
$$\\begin{aligned}
g(\\chi_e) = \\left(3.7\\chi_e^3+31\\chi_e^2+12\\chi_e+1\\right)^{-4/9}\\;,
\\label{gfactor}\\end{aligned}$$
which for *χ*<sub>*e*</sub> → 0, *g* → 1. The condition
*χ*<sub>*e*</sub> = 1 corresponds to *g*(*χ*<sub>*e*</sub>) = 0.18, but
even for *χ*<sub>*e*</sub> = 0.1 this factor has a value of
*g*(*χ*<sub>*e*</sub>) = 0.66. The time averaged field strength
parameter $a_0/\\sqrt{2}$ (for linear polarization) is used to
approximate ⟨*g*(*χ*<sub>*e*</sub>)⟩ ≈ *g*(⟨*χ*<sub>*e*</sub>⟩), which
is valid for *χ*<sub>*e*</sub> ≪ 1.

### LWFA particle distribution

In a laser wakefield accelerator in the strongly non-linear regime the
electron trajectories in
*ξ* = *z* − *v*<sub>*p*</sub>*t*, *p*<sub>*z*</sub> phase space follow
an approximately parabolic trajectory of the form
*p*<sub>*z*</sub>/*p*<sub>*z*0</sub> = (1−*ξ*<sup>2</sup>/*r*<sub>*b*</sub><sup>2</sup>),
where *r*<sub>*b*</sub> is the bubble radius. Assuming a uniform
continuous injection over a region *Δ**ξ*<sub>0</sub> in phasespace, for
sufficiently long that the whole orbit is filled, the number of
electrons *d**N*/*d**p*<sub>*z*</sub> is proportional to the thickness
of the filled region *Δ**ξ*(*p*<sub>*z*</sub>), which for nested
parabolic trajectories is:
$$\\frac{\\Delta\\xi(p_z)}{2r_b} = \\left\\{
\\begin{array}{l l}
\\sqrt{1-\\frac{p_z}{p\_{z0}}} - \\sqrt{1-\\frac{p_z+\\Delta p}{p\_{z0}}}\\;, & p_z \<p\_{z0}-\\Delta p\\;,\\\\
\\sqrt{1-\\frac{p_z}{p\_{z0}}}\\;, &p_z \\geq p\_{z0}-\\Delta p\\;.
\\end{array}\\right.$$
where *Δ**p* is the difference in the maximum momentum between the two
nested orbits. Hence the distribution function in *p*<sub>*z*</sub>
space is given by:
$$f(p_z) = C\\left\\{
\\begin{array}{l l}
\\frac{3}{2}\\sqrt{1-\\frac{p_z}{p\_{z0}}} \\left(1- \\sqrt{1-\\frac{\\Delta p}{p\_{z0}-p_z}}\\;\\right)\\;, & p_z \<p\_{z0}-\\Delta p\\;,\\\\
\\frac{3}{2}\\sqrt{1-\\frac{p_z}{p\_{z0}}}\\;, &p_z \\geq p\_{z0}-\\Delta p\\;.
\\end{array}\\right.$$
where
$$C = \\frac{1}{ 1 -\\left(1-\\frac{\\Delta p}{p\_{z0}}\\right)^{3/2}}\\;,$$
is a constant that normalizes the integral of the distribution function
to 1. In the limit that *Δ**p* → 0, the normalized distribution reduces
to:
$$f(p_z) = \\frac{1}{2\\sqrt{p\_{z0}\\left(p\_{z0} - p_z\\right)}}\\;,$$
which is equivalent to the distribution in reference .

### Laser Model

For a laser pulse propagating in the  + **x̂**<sub>3</sub> direction with
four-potential described by:
*A*<sup>*μ*</sup> = ℜ\[{*A*<sub>0</sub>}<sup>*μ*</sup>(*x*<sup>*α*</sup>)*e*<sup>*i**κ*<sub>*α*</sub>*x*<sup>*α*</sup></sup>*f*(*κ*<sub>*α*</sub>*x*<sup>*α*</sup>/*ω*<sub>0</sub>*t*<sub>*L*</sub>)\] ,
where {*A*<sub>0</sub>}<sup>*μ*</sup>(*x*<sup>*α*</sup>) is the spatial
distribution of four-potential, in this case
*κ*<sub>*α*</sub> = {*ω*<sub>0</sub>, 0, 0, *ω*<sub>0</sub>/*c*} is the
laser four wavevector,
*f*(*κ*<sub>*α*</sub>*x*<sup>*α*</sup>/*ω*<sub>0</sub>*t*<sub>*L*</sub>)
is a function of time describing the temporal envelope. The
spatial-temporal distribution of a tightly focused pulse that satisfies
the vacuum Maxwell’s equations is in general very complicated, but is
easier to formulate in terms of potentials than fields. That is because
it is possible to have a purely transverse (to propagation) vector
potential and satisfy the vacuum Maxwell’s equations, something that is
not possible with fields. These can be formulated by using the
Lorentz-invariant Lorenz gauge condition
∂<sub>*μ*</sub>*A*<sup>*μ*</sup> = 0. Using a slowly varying envelope
approximation, and using a transverse vector potential linearly
polarized in the $\\hat{\\mathbf{x}}\_1$ direction with propagation in
the $\\hat{\\mathbf{x}}\_3$ direction, this can be approximated as
{*A*<sub>0</sub>}<sup>0</sup> =  − (*i**c*/*ω*<sub>0</sub>)∂{*A*<sub>0</sub>}<sup>1</sup>/∂*x*<sub>1</sub>
. Here, vector and scalar potentials with corrections to the basic
Gaussian optics formulation were introduced up to order
*θ*<sub>0</sub><sup>2</sup>, where
*θ*<sub>0</sub> = 2*c*/*ω*<sub>0</sub>*w*<sub>0</sub> is the asymptotic
divergence angle of a Gaussian laser beam with a waist of
*w*<sub>0</sub>. This yields potentials:

$$\\{A_0\\}^1  =  \\left\[1+\\frac{\\theta_0^2}{2}\\left(\\frac{1-i\\zeta}{1+\\zeta^2}\\right)\\left(1-\\left(\\frac{1-\\zeta^2}{2\\left(1+\\zeta^2\\right)}\\right)\\rho^2\\right)\\right\]\\Psi_0\\;,
    \\label{eq:laser_model_A\_1}$$
$$\\{A_0\\}^0  =  i\\theta_0\\xi_1e^{-i\\tanh^{-1}\\zeta}\\left\[\\{A_0\\}^1-{\\theta_0}^2\\left(\\frac{1-\\zeta^2}{1+\\zeta^2}\\right)\\Psi_0\\right\]\\;,
    \\label{eq:laser_model_A\_0}$$
and {*A*<sub>0</sub>}<sup>2</sup> = {*A*<sub>0</sub>}<sup>3</sup> = 0,
where
$$\\Psi_0=\\frac{e^{-i\\tanh^{-1}\\zeta-(1+i\\zeta)\\rho^2}}{\\sqrt{1+\\zeta^2}}\\;,
    \\label{eq:laser_model_Psi}$$
$\\rho=\\sqrt{{x_1}^2+{x_2}^2}/w_0$, and
*ζ* = *x*<sub>3</sub>*θ*<sub>0</sub>/*w*<sub>0</sub>.
*w*<sub>0</sub>/*θ*<sub>0</sub> is the Rayleigh range of the laser.
Higher order corrections to the field structure could be employed to
account for extremely tight focusing, but here we restrict our numerical
calculations to foci with *w*<sub>0</sub> \> *λ*, where *λ* is the laser
wavelength; these corrections in *θ*<sub>0</sub><sup>2</sup> are of
magnitude
(1/*π*<sup>2</sup>)*λ*<sup>2</sup>/*w*<sub>0</sub><sup>2</sup>, so these
corrections are up to 10 % of the zero order fields and can’t be
considered negligible, but the next order corrections are
*θ*<sub>0</sub><sup>4</sup> and therefore of less importance.

### Wiggler model

(This section thanks to Linyu Lin) The following equation used to
describe a wiggler magnetic field structure in *x*, *y* and *z* that
satisfies Maxwell’s equations, based on reference :
$$B\_{x} = -\\frac{k\_{x}}{k\_{y}}\\sin(k\_{x}x)\\sinh(k\_{y}y)\\cos(k\_{z}z)$$

*B*<sub>*y*</sub> = cos (*k*<sub>*x*</sub>*x*)cosh (*k*<sub>*y*</sub>*y*)cos (*k*<sub>*z*</sub>*z*)

$$B\_{z} = -\\frac{k\_{z}}{k\_{y}}\\cos(k\_{x}x)\\sinh(k\_{y}y)\\sin(k\_{z}z)$$
By the relation *B* = ∇ × **A** and assuming *A*<sub>*y*</sub> = 0, we
can work out a vector potential that generates these fields:
$$A\_{x} = \\frac{k\_{z}}{k\_{y}^2}\\cos(k\_{x})\\cosh(k\_{y}y)\\sin(k\_{z}z)$$

*A*<sub>*y*</sub> = 0

$$A\_{z} = -\\frac{k\_{x}}{k\_{y}^2}\\sin(k\_{x})\\cosh(k\_{y}y)\\cos(k\_{z}z)$$
In the code, *k*<sub>*x*</sub>, *k*<sub>*y*</sub> and *k*<sub>*z*</sub>
are specified via:
$$k_z=\\frac{2\\pi}{\\lambda\_{wiggler}}\\;,$$
where *λ*<sub>*w**i**g**g**l**e**r*</sub> is the wiggler period,
$$k_x=\\frac{\\pi}{L\_{wiggler}}\\;,$$
where *L*<sub>*w**i**g**g**l**e**r*</sub> is the wiggler “gap”,
representing the gap between the magnets and
$$k_y=\\sqrt{k_x^2+k_z^2}\\;,$$
to satisfy Maxwell’s equations. The finite size of the wiggler is
represented by multiplying the vector potential by two envelope
functions – in the *x* direction:
$$f\_{wiggler,x} = \\frac{1}{2}\\left\[1-\\tanh\\left(\\frac{4\|x\|}{L\_{wiggler}}-1\\right)\\right\]\\;,$$
and
$$\\begin{aligned}
f\_{wiggler,z} = \\frac{1}{4}\\left\[1+\\tanh\\left(2k_z\\left(z-z_0-\\frac{\\pi}{k_z}\\right)\\right)\\right\]\\left\[1-\\tanh\\left(2k_z\\left(z-z_f+\\frac{\\pi}{k_z}\\right)\\right)\\right\]\\;,\\nonumber\\\\\\nonumber\\\\\\end{aligned}$$
where *z*<sub>0</sub> is the *z* position of the start of the wiggler,
and *z*<sub>*f*</sub> is the *z* position of the end of the wiggler.

### Bubble model

A plasma “bubble” (strongly nonlinear wakefield or “blowout” regime) is
modeled as a potential of the form:
$$\\begin{aligned}
a^\\mu=a_b^\\mu
\\left\\{ 
\\begin{array}{l l}
\\frac{r^2}{r_0^2}-1 & \\quad {r\\leq r_0}\\\\
  \\frac{r_S}{r_0}\\left\[1-\\frac{\\left(r_0+r_S-r\\right)^2}{r_S^2}\\right\] & \\quad {r_0\<r\\leq r_0+r_S}\\\\ 
  0 & \\quad {r>r_0+r_S}\\\\
  \\end{array} \\right. \\end{aligned}$$
where *r*<sub>0</sub> and *r*<sub>*S*</sub> are the radius of the bubble
and thickness of the electron sheath,
*r* = \[*z*−*v*<sub>*g**r*</sub>(*τ*−*τ*<sub>0</sub>)\]<sup>2</sup> + *x*<sup>2</sup> + *y*<sup>2</sup>,
and
*a*<sub>*b*</sub><sup>*μ*</sup> = *ϕ*<sub>*b*</sub>{1, 0, 0, *v*<sub>*g**r*</sub>}.
The thickness of the electron sheath is taken to be *r*<sub>0</sub>/5,
c.f. , and the bubble potential
*e**ϕ*<sub>*b*</sub>/*ϕ*<sub>0</sub> = 3.5, where
*ϕ*<sub>0</sub> = *m*<sub>*e*</sub>*c*<sup>2</sup>/*e* includes an
azimuthal magnetic field through the inclusion of *A*<sub>*z*</sub>. At
the end of the interaction, the bubble potential amplitude is linearly
decreased and its radius linearly increased over a length known as the
ramp. This performs the dual role of both modeling the particles exiting
the plasma and also ensuring that there are no discontinuities that may
lead to spectral artifacts.

<div class="center">

<figure>
<embed src="osirissim.pdf" id="bubble" style="width:3.2in" /><figcaption aria-hidden="true">(color online) Electron number density (image) and electrostatic potential, <span class="math inline"><em>ϕ</em></span> (white contours), normalized to <span class="math inline"><em>ϕ</em><sub>0</sub> = <em>m</em><sub><em>e</em></sub><em>c</em><sup>2</sup>/<em>e</em></span> from a two-dimensional particle-in-cell simulation using the code <span>Osiris</span> <span class="citation" data-cites="osiris"></span>. Data are taken at a time <span class="math inline"><em>t</em> = 1576</span> fs into the simulation, with initial conditions <span class="math inline"><em>n</em><sub><em>e</em></sub>/<em>n</em><sub><em>c</em></sub> = 0.01</span>, <span class="math inline"><em>a</em><sub>0</sub> = 4.0</span>, <span class="math inline"><em>w</em><sub>0</sub> = 70<em>c</em>/<em>ω</em><sub><em>p</em></sub></span>.</figcaption>
</figure>

</div>

The accuracy of such a representation needs to be carefully considered,
due to the change in potentials over the duration of an interaction and
the importance of the self interaction of the trapped electron bunch.
Figure
<a href="#bubble" data-reference-type="ref" data-reference="bubble">3</a>
shows data from a two-dimensional particle-in-cell simulation using the
code Osiris . Although the electron number density profile is very
non-circular, the resulting potential is very close to a circular
cross-section in the vicinity of the ‘bubble’ itself. In the simulation,
the laser had a pulse duration of 65 *ω*<sub>0</sub>, where
*ω*<sub>0</sub> is the laser angular frequency.

Effects due to electron trajectory crossing at the rear of the bubble
can be approximated by the addition of a potential of the form
$$\\phi\_{b} = \\phi\_{0b}\\exp\\left\[-\\sqrt{\\frac{4\\left(z+r_0+\\frac{r_S}{2}\\right)^2}{r_S^2}+\\frac{4r^2+z^2}{r_0^2}}\\;\\right\]$$
The reason for this form of the function is so that the Laplacian of the
potential, i.e. the plasma free charge density, is an exponential, which
is always positive. A Gaussian potential, for example, would represent a
density that went positive and negative.

### Channel model

The plasma channel is simply a scalar potential of the form:
$$\\phi = \\phi_0 \\frac{r^2}{r_0^2}\\;,$$
where $r = \\sqrt{x^2+y^2}$.

### Above Threshold Ionization model

The code has a very simple option to represent either ionization or
vacuum production of the particle using an above threshold model. The
user defines a threshold *E*<sub>*T*</sub>. When the field strength
exceeds this threshold for the first time, the particle is allowed to be
accelerated. The code can then use either of the threshold conditions:
\|*E*\| \> *E*<sub>*T*</sub> ,
where \|*E*\| is the magnitude of the electric field, or a form using
the first Poincare invariant can be used
$$\\frac{1}{2}\\sqrt{F\_{\\mu\\nu}F^{\\mu\\nu}} =\\sqrt{E^2-B^2}>  E_T\\;.$$
Note that the latter condition means a plane wave will not free a
particle.