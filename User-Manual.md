## Main

-   Dump Parameters

    -   *Dump to New Folder*: Data are written to the folder
        *output/run*. If this switch is **on** RDTX creates a new folder
        *runXXX*, where *XXX* is a number 1 larger than any other folder
        – use this to not overwrite existing data.

    -   *Dump fields*: If **on**, the four-potentials on a grid are
        outputted from code for visualization.

    -   *Moving frame*: If **on**, data are output in the frame with
        transformed coordinate *z* → *z* − *c**t*.

-   Field Dump Parameters

    -   *N field dumps*: The total number of field output files, at
        regular intervals. The field data are output in the *x* − *z*
        plane at *y* = *y*<sub>*s**l**i**c**e*</sub>.

    -   *y slice*: The value of *y*<sub>*s**l**i**c**e*</sub>, which
        defines the plane on which fields are output.

    -   *Nx*: Field output – number of grid cells in *x*.

    -   *Nz*: Field output – number of grid cells in *z*.

    -   *xsize*: Field output – the *x* axis spans
         − *x*<sub>*s**i**z**e*</sub>/2 ≤ *x* ≤ *x*<sub>*s**i**z**e*</sub>/2.

    -   *zsize*: Field output – the *z* axis spans
         − *z*<sub>*s**i**z**e*</sub>/2 ≤ *z* ≤ *z*<sub>*s**i**z**e*</sub>/2.

-   Time Parameters

    -   *N Time steps*: The number of time steps in the simulation.

    -   *max proper time*: The equations of motion are integrated from 0
        to *max proper time* equally divided by the number of steps, in
        time from the particles point of view, i.e. proper time. Hence
        in the “laboratory” frame, the length of the simulation in time
        depends on the particle energy.

    -   *max lab time*: Truncates the particle data output to a maximum
        time in the laboratory frame. Field output is at times from 0 to
        *max lab time* at intervals given by the number of field dumps.

-   Normalization Parameters

    -   *omega_0*: Normalizing frequency *ω*<sub>0</sub>.

    -   *rw0rp*: Ratio of normalizing frequency *ω*<sub>0</sub> to
        plasma frequency *ω*<sub>*p*</sub>.

-   Radiation Force Parameters

    -   *Radiation force on*: If **on**, radiation reaction force term
        is included in calculation.

-   Models

    -   *{With Focusing, No Focusing}*: Switch to select whether laser
        pulses focus as a Gaussian pulse, or just propagate as a plane
        wave with a transverse envelope without varying transverse
        dimension.

    -   *{Asymmetric Gaussian Pulse, Truncated Gaussian Pulse, Square
        Pulse}*: Switch to select the temporal profile of the laser.
        Asymmetric Gaussian Pulse is a pulse with a Gaussian temporal
        profile, but on the leading edge, the temporal width of the
        pulse can be reduced or expanded. Truncated Gaussian Pulse is a
        pulse with a Gaussian temporal profile, but it is truncated to
        zero after 3 e-foldings. Square pulse is a boxcar function
        temporal function.

    -   *{PLAD, LAD, QLAD}*: Switch to select the radiation force model.
        PLAD is the “Physical-Lorentz-Abraham-Dirac” expression given in
        ref , LAD is the Lorentz-Abraham-Dirac expression, in the form
        given in the same paper, and QLAD is the LAD model modified to
        include the quantum correction of Kirk , a Gaunt factor for
        synchrotron radiation. See section
        <a href="#RRsec" data-reference-type="ref" data-reference="RRsec">4.2.1</a>
        for more details.

    -   *{Gaussian bunch, Uniform bunch}*: Switch to select the particle
        distribution function shape. Gaussian bunch means the particles
        are randomly selected according to a Gaussian function in
        position and momentum spaces. Uniform bunch means the particles
        are randomly selected according to a boxcar (rectangle) function
        in position and momentum spaces.

## Laser Pulse 1/2

There are two Gaussian laser pulses available, both have almost
identical parameters. Each laser is actually made up of a superposition
of two laser pulses, to enable arbitrary polarization radiation
(circular, elliptical, linear). The field strength of the laser is
defined in such a way so that a same energy pulse is defined independent
of the polarization. The root-mean-square normalized vector potential
$a\_{RMS} = \\sqrt{\\langle a\\rangle}$ is input into the code. Note
that for linear polarization this means it should be input a factor of
$\\sqrt{2}$ smaller than the normal *a*<sub>0</sub> parameter.

-   Laser 1/2 Parameters

    -   *Launch {first,second} laser pulse*: If **on**, this laser pulse
        is included in calculation.

    -   *rww0*: Ratio of laser central frequency to normalizing
        frequency.

    -   *a_RMS*: Root-mean-square normalized vector potential
        $a\_{RMS} = \\sqrt{\\langle a\\rangle}$.

    -   *t0*: Pulse duration. At 1/*e*<sup>2</sup> for Gaussian, and at
        edge of rectangle for a square pulse.

    -   *w0*: Gaussian beam waist.

    -   *delay*: Distance of initial pulse centroid from origin.
        Positive values move the pulse backwards relative to its
        propagation direction.

    -   *z focus*: Distance of focus of pulse from origin. Positive
        values move the focus forwards relative to the pulse propagation
        direction.

    -   *group velocity*: Velocity of envelope function of laser.

    -   *phase velocity*: Velocity of fast oscillation phase of laser.

    -   *{phase1,phase2}*: Constant phase terms for the two sub pulses.
        For circular polarization there should be a *π*/2 difference
        between the two values and for linear polarization there should
        be 0 difference.

    -   *{phi_pol1,phi_pol2}*: Angle measured from the *x* axis in the
        plane perpendicular to **k**<sub>0</sub> defining the
        polarization direction of each of the sub pulses. For circular
        polarization there should be a *π*/2 difference between the two
        values and for linear polarization there should be 0 difference.

    -   *theta_k0*: Angle, measured from the *z* axis in the *x* − *z*
        plane, defining the laser propagation direction
        **k**<sub>0</sub>.

## Plasma Structures

-   Plasma Wakefield Parameters

    -   *Include Wakefield*: If **on**, plasma wakefield structure
        included in simulation.

    -   *{Bubble,Linear Wakefield}*: Switch to select the type of plasma
        wakefield. “Bubble” is an approximation of a highly non-linear
        wakefield, as in Gordieko and Pukhov . “Linear Wakefield” is a
        simple sinusoidal potential with a Gaussian transverse profile.

    -   *Radius*: Radius of wakefield structure (radius of spherical
        cavity for bubble, or transverse size for linear wakefield).

    -   *Potential (Phi)*: Wakefield potential.

    -   *Phase Velocity*: Velocity of the wakefield structure along the
        *z* axis.

    -   *Plasma Length*: Simulates a finite length plasma. If greater
        than 0, at a propagation distance of “Plasma Length”, the
        wakefield is modified as if the density was changing as a linear
        ramp of length “Plasma Ramp”. The structure grows in size
        consistent with the local *c*/*ω*<sub>*p*</sub>.

    -   *Plasma Ramp*: Length of the linear ramp in effective density
        described above.

    -   *Delay*: Distance of leading edge of wakefield from origin.
        Positive values move the wakefield backwards relative to its
        propagation direction.

    -   *Sheath thickness*: The bubble has a skin layer potential that
        is consistent with quasineutrality – i.e. if the density is
        calculated from the potential, the integral of the density is
        zero over all space. The skin layer is approximated as a top hat
        function in density, i.e. a parabolic potential, with a
        thickness given by this parameter. (Ignored for linear
        wakefield).

    -   *Aspect ratio*: Allows a ellipsoidal bubble structure by
        increasing the size along the *z* axis by this factor. (Ignored
        for linear wakefield).

    -   *Phi bunch*: This adds a potential to the normal bubble
        potential representing electron bunch crossing at the rear of
        the bubble – see appendix for details.(Ignored for linear
        wakefield).

-   Parabolic Channel parameters

    -   *Include Parabolic Channel*: If **on**, parabolic plasma channel
        included in simulation.

    -   *Potential (Phi)*: Channel potential.

    -   *Radius*: Radius of channel structure.

## Magnetic fields

-   Uniform Magnetic Field Parameters

    -   *B field on*: If **on**, a static magnetic field is included in
        the simulation.

    -   *B field magnitude*: Magnitude of magnetic field in units of
        *ω*<sub>0</sub>*m*<sub>*e*</sub>/*e*.

    -   *B field direction*: Unit vector represented by *x*, *y* and *z*
        components that specify direction of field. Code will normalize
        vector to 1.

-   Wiggler Parameters

-   *Wiggler on*: If **on**, a simple wiggler model is included in the
    simulation. Refer to section
    <a href="#wigglermod" data-reference-type="ref" data-reference="wigglermod">4.2.4</a>
    for details of the field structure.

-   *Field Strength*: Peak field strength of the wiggler, in normalized
    units.

-   *Wiggler start*: Defines the start position of the wiggler.

-   *Wiggler period*: Defines the period of the wiggler.

-   *N periods*: Defines the total number of periods in the wiggler.

-   *Magnet width*: Represents the gap between magnets. Refer to section
    <a href="#wigglermod" data-reference-type="ref" data-reference="wigglermod">4.2.4</a>
    for details of the field structure.

## Particle bunch

-   Particle Parameters

    -   *Npar*: Number of particles.

    -   *Size of bunch*: If “Macroparticle” is selected, particle will
        represent a cloud of particles rather than a single particle.
        “Size of bunch” is *N*<sub>*B*</sub>, the number of particles in
        the macroparticle cloud.

    -   *Density of bunch*: If “Macroparticle” is selected, this
        represents the density of the particle cloud *ρ*<sub>0</sub>
        normalized to the critical density corresponding to the
        normalizing frequency.

    -   *Macroparticle*: If **on**, particle will represent a cloud of
        particles rather than a single particle.

    -   *Bunch width*: 3 numbers that specify the initial spread in *x*,
        *y* and *z* of the bunch, respectively. If a “Gaussian bunch” is
        chosen it is the 1/*e* width, if a “Uniform bunch” is chosen, it
        is the radius of the rectangular distribution. For 1 particle
        only these are silently ignored.

    -   *Bunch center*: 3 numbers that specify the initial center of the
        distribution, or for 1 particle its initial position, in *x*,
        *y* and *z* space.

    -   *Bunch momentum spread*: 3 numbers that specify the initial
        spread in *v*<sub>*x*</sub>, *v*<sub>*y*</sub> and
        *v*<sub>*z*</sub> of the bunch, respectively. If a “Gaussian
        bunch” is chosen it is the 1/*e* width, if a “Uniform bunch” is
        chosen, it is the radius of the rectangular distribution. For 1
        particle only these are silently ignored.

    -   *Bunch momentum*: 3 numbers that specify the initial center of
        the distribution, or for 1 particle its initial position, in
        *v*<sub>*x*</sub>, *v*<sub>*y*</sub> and *v*<sub>*z*</sub>
        space. The Lorentz factor is calculated from
        \|*v*\|<sup>2</sup>.

    -   *Bunch z focus*: *z* position of the focus of the bunch measured
        from the bunch center *z* position, with 0 meaning no focusing
        and a positive value giving a focusing bunch (as opposed to
        defocusing for negative values) regardless of the bunch
        direction in *z*. Focusing only works along *z* direction.

    -   *LWFA vz distribution*: If **on**, then the momentum
        distribution in the *z* direction is given by the LWFA
        distribution described in section
        <a href="#lwfadist" data-reference-type="ref" data-reference="lwfadist">4.2.2</a>.

    -   *N par dumps*: The number of time steps where particle data are
        written to file, i.e. down sampling the actual number of time
        steps in the simulation.

    -   *Dump particle dat*: If **on**, particle data are written to
        file.

    -   *Dump lab time*: If **on**, data is written at intervals in
        laboratory time rather than proper time.

    -   *q_over_m*: Charge to mass ratio of particle normalized to
        \|*e*\|/*m*<sub>*e*</sub>, i.e. for an electron this takes the
        value  − 1.

-   Bound Particle Parameters

    -   *Bound Particle on*: If **on** then a very simple “above
        threshold ionization” model is implemented. See section
        <a href="#ionizationmodel" data-reference-type="ref" data-reference="ionizationmodel">4.2.7</a>
        for details. Note that this overrides any initial momentum
        defined for the particles, as they are all assumed to be at rest
        if this is used.

    -   *Threshold*: When the laser electric field magnitude/Poincare
        invariant exceeds this limit for the first time, the particle is
        freed.

    -   *Poincare F on*: If **on** then the condition for freeing
        particle involves the first Poincare invariant. See section
        <a href="#ionizationmodel" data-reference-type="ref" data-reference="ionizationmodel">4.2.7</a>
        for details.

## Virtual Spectrometer

-   *Calculate Spectrum*: If **on**, then spectrum is calculated from
    particle trajectories. This is an addition series of loops so can
    greatly increase the calculation time.

-   *Coherent Addition*: If **on**, when the spectrum is calculated the
    contributions from different particles are calculated coherently.
    Otherwise, the code calculates a spectrum for each particle and then
    sums the spectra.

-   *Omega max*: The maximum frequency to be calculated in the spectrum.

-   *Omega min*: The minimum frequency to be calculated in the spectrum.
    If the a logarithmic scale is chosen, this cannot take a value of
    zero.

-   *N omega points*: The number of frequency points *N*<sub>*ω*</sub>
    that the data are calculated on.

-   *Log Omega*: If **on**, the frequency bins are distributed
    logarithmically, i.e. the spacing between bins *Δ**ω* is such that
    the frequencies are calculated at point *i* as
    *ω*<sub>*i*</sub> = *ω*<sub>*m**i**n*</sub>exp (*i**Δ*), where
    *Δ* = ln (*ω*<sub>*m**a**x*</sub>/*ω*<sub>*m**i**n*</sub>)/(*N*<sub>*ω*</sub>−1).

-   *theta scatter max*: The maximum angle, in radians, to be calculated
    in the angular distribution.

-   *theta scatter min*: The minimum angle, in radians, to be calculated
    in the angular distribution.

-   *N theta bins*: The number of angles to be calculated for the
    angular distribution. If only one angle is calculated it is equal to
    the value of“theta scatter min”.

-   *Separate polarizations*: If **on**, the code outputs data for two
    orthogonal polarizations for the radiation. The two polarizations
    are defined as in section
    <a href="#polsec" data-reference-type="ref" data-reference="polsec">4.1.2</a>.

-   *Do endpoint integral*: If **on**, the code takes integral to
    infinity at endpoints. See section
    <a href="#secendpoints" data-reference-type="ref" data-reference="secendpoints">4.1.3</a>
    for details.

-   *Endpoint damping*: If **on**, the code applies gaussian frequency
    filter at endpoints to damp high frequency components associated
    with the finite window. See section
    <a href="#secendpoints" data-reference-type="ref" data-reference="secendpoints">4.1.3</a>
    for details.

-   *Filter width lower*: Width of gaussian filter *τ*<sub>*d*1</sub>
    near *τ* = 0. Ignored if *τ*<sub>*d*1</sub> = 0 or less. See section
    <a href="#secendpoints" data-reference-type="ref" data-reference="secendpoints">4.1.3</a>
    for details.

-   *Filter width upper*: Width of gaussian filter *τ*<sub>*d*2</sub>
    near *τ* = *τ*<sub>*m**a**x*</sub>. Ignored if
    *τ*<sub>*d*2</sub> = 0 or less. See section
    <a href="#secendpoints" data-reference-type="ref" data-reference="secendpoints">4.1.3</a>
    for details.

-   *Time max*: If non zero, this truncates the numerical integration
    after time *Time max*. Useful for simulating one period of a
    periodic function, for example.

-   *{Second Order, First Order, Zeroth Order}*: Switch to select order
    of interpolation scheme in virtual spectrometer. See section
    <a href="#numspecsec" data-reference-type="ref" data-reference="numspecsec">4.1</a>
    for details.