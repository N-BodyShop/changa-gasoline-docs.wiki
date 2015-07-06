Here you can find a description of all the parameters supported by
ChaNGa. This list is probably incomplete, so please update this page if
you notice something missing.

Normally parameters are set by a keyword in the parameter file. Note
that these keywords follow a
[http://en.wikipedia.org/wiki/Hungarian\_notation Hungarian Notation]
style where the first few characters indicate the type of variable.
Parameters can be set (or overwritten) by command line switches as well.

== Parallel Performance Options ==

-   <code>nBucket</code>: Maximum number of particles in the leaves of
    the tree. This is <code>-b</code> in the command line. This is a
    time space trade-off. Raise this number and you will save space
    because the tree is smaller, but gravity calculations will be more
    expensive. Lower this number and gravity calculations will be
    faster. If the number is too low, gravity can slow down again due to
    less processor pipelining.

== Boundary condition options ==

-   <code>bPeriodic</code> Use periodic boundary conditions. The command
    line version is <code>+per</code>.

-   <code>nReplicas</code> Number of periodic replicas in each
    direction. The default is 1 for periodic boundary conditions.

-   <code>dPeriod</code> Box size for cubical periodic boundary
    conditions. The command line option is <code>-L</code>. The default
    is 1.0. Periodic volumes are centered on 0.0.

-   <code>dxPeriod, dyPeriod, dzPeriod</code> : Box size in the x, y and
    z directions, respectively. The command line options are <code>-Lx,
    -Ly, -Lz</code>. The default is 1.0.

-   <code>bEwald</code> Use Ewald expansion for periodic forces. The
    command line option is <code>+ewald</code>.

-   <code>dEwCut</code> Real space cutoff in the Ewald expansion. The
    command line option is <code>-ewc</code>. The default is 2.6.

-   <code>dEwhCut</code> Fourier space cutoff in the Ewald expansion.
    The command line option is <code>-ewh</code>. The default is 2.8.

== Cosmology options ==

-   <code>bComove</code>: Use cosmological comoving coordinates for
    integration. The default is off.

-   <code>dHubble0</code>: Hubble constant in system units. The default
    is 0.0.

-   <code>dOmega0</code>: Comoving density of matter in units of the
    current critical density.

-   <code>dLambda</code>: Cosmological constant in units of the current
    critical density.

-   <code>dOmegaRad</code>: Comoving density of radiation in units of
    the current critical density.

-   <code>dOmegab</code>: Comoving density of baryons in units of the
    current critical density.

-   <code>dQuintess</code>: Comoving density of a "Quintessence" field
    (with equation of state parameter w = -1/2) in units of the current
    critical density.

-   <code>dRedTo</code>: Final redshift to which to run the simulation.

== Timestepping options ==

-   <code>dDelta</code> : The timestep to use when integrating the
    equations of motion in the simulation. The command line version of
    this is <code>-dt</code>. If multistepping is used, this is the
    largest allowed timestep that a particle can have.
-   <code>nSteps</code> : The total number of steps (of size
    <code>dDelta</code>) to complete. The command line option for this
    is <code>-n</code>.
-   <code>killAt</code> : Stop the simulation after this timestep. The
    command line option for this is <code>-killat</code>. This is used
    for benchmarking or testing the initial part of a simulation.
-   <code>bStaticTest</code> : don't move the particle between gravity
    calculations. This is for a static test of performance. The command
    line option is <code>+st</code>.
-   <code>dEta</code> : The eta parameter is a dimensionless prefix that
    controls the scale of the timestep picking criterion. That is, to
    pick smaller, more conservative timesteps, use a smaller eta. The
    command line version of this is <code>-eta</code>.
-   <code>bEpsAccStep</code>: This is the default timestep picking
    criteria. The timestep this algorithm picks is
    <math>\eta \sqrt{\epsilon/a}</math> where <math>\epsilon</math> is
    the particle's softening length and a is the particle's
    acceleration.
-   <code>bGravStep</code>: This is an alternate timestep picking
    criteria. The timestep this algorithm picks is
    <math>\eta/\sqrt{G \rho}</math> where <math>\rho</math> is an
    estimate of the local density: <math>\rho = max((m\_i + m\_j) /
    r\_{ij}\^3)</math> where <math>m\_i</math> is the mass of the ith
    particle and the maximum is taken over all interactions with that
    particle.
-   <code>iMaxRung</code>: Maximum rung for timestepping. The base
    timestep (<code>dDelta</code>) is divided into power-of-2 rungs, and
    this parameter sets the largest power-of-2 into which the base step
    can be divided. This parameter is ignored and is here for backwards
    compatibility with PKDGRAV. The compiled in value is 30.

== Force accuracy options ==

-   <code>dTheta</code> : The opening angle that determines when to open
    a branch in the tree. Smaller <code>dTheta</code> means more nodes
    will be opened, resulting in a more accurate, slower, calculation.
    The command line version of this is <code>-theta</code>.
-   <code>dTheta2</code> : Opening angle to use at later redshifts in a
    cosmological simulation. The command line option is
    <code>-theta2</code>.
-   <code>daSwitchTheta</code> : Expansion factor (1/1+z) at which to
    switch from <code>dTheta</code> to <code>dTheta2</code>. The command
    line option is <code>-aswitchTheta</code>. The default is 1/3 (z =
    2).
-   <code>iOrder</code> : Order of multiple expansion to use. This is
    ignored and is here for backwards compatibility with PKDGRAV. In
    ChaNGa, the multiple order is set by the compile time define
    <code>-DHEXADECAPOLE</code>. Multipole expansions are to quadrapole
    order if HEXADECAPOLE is not set.
-   <code>bDoGravity</code> : Enable gravitational forces. The command
    line option is <code>-g</code>. The default is enabled.
-   <code>dSoft</code> : Set the gravitational softening of all the
    particles. The command line option is <code>-e</code>. The default
    is to read in the softenings from the input file.
-   <code>bPhysicalSoft</code> : For cosmology simulations, use physical
    rather than comoving softenings. The command line option is
    <code>+PhysSoft</code>. This only has an effect if ChaNGa is
    compiled with the <code>-DCHANGESOFT</code> define.
-   <code>dSoftMax</code> : Maximum comoving softening when using the
    <code>bPhysicalSoft</code> parameter. The command line option is
    <code>eMax</code>.
-   <code>bSoftMaxMul</code> : Specify that <code>dSoftMax</code> is a
    multiplier rather than an absolute maximum. The command option is
    <code>+SMM</code>. If set, the maximum softening is softening times
    <code>dSoftMax</code>. That is, the softening becomes comoving for
    <code>1 + z \> dSoftMax</code>.

== Smooth Particle Hydrodynamics options ==

-   <code>nSmooth</code> : The number of particles in the SPH smoothing
    kernel. The command line option is <code>-nsm</code>. The default is
    32.

-   <code>bDoGas</code> : Enable gas dynamics. The command line option
    is <code>+gas</code>.

-   <code>bFastGas</code> : Enable fast inverse neighbor finding for
    SPH. The command line option is <code>+Fgas</code>.

-   <code>dFracFastGas</code> : Fraction of active particles below which
    the FastGas algorithm is used. The command line option is
    <code>-ffg</code>.

-   <code>dhMinOverSoft</code> : Minimum smoothing as a fraction of the
    gravitational softening. Currently this is ignored.

-   <code>bViscosityLimiter</code> : Use Balsara limiter on viscosity.
    The command line option is <code>+vlim</code>. Default is on.

-   <code>iViscosityLimiter</code> : Alternative way to set the Balsara
    limiter. The command line option is <code>-ivlim</code>.

-   <code>bGasAdiabatic</code> : Use an adiabatic equation of state. The
    command line option is <code>+GasAdiabatic</code>.

-   <code>bGasIsothermal</code>: Use an isothermal equation of state.
    The command line option is <code>+GasIsothermal</code>.

-   <code>dMsolUnit</code>: Solar masses per system mass unit. The
    command line option is <code>-msu</code>.

-   <code>dKpcUnit</code>: Kiloparsecs per system length unit. The
    command line option is <code>-kpcu</code>.

The time unit is determined from the above units under the assumption
that G = 1. That is the time unit will be <math>\sqrt{1/G \rho}</math>.

-   <code>ddHonHLimit</code> : limit on relative change in smoothing
    length. For the <code>bFastGas</code> algorithm to be efficient,
    there needs to be a limit on how much the smoothing length can
    change per timestep. This sets such a limit on
    <math>|\delta h|/h</math>. The default is .1. The command line
    option is <code>-dhonh</code>.

-   <code>dConstAlpha</code> : the alpha parameter in the artificial
    viscosity formula. The default is 1.0. The command line option is
    <code>-alpha</code>.

-   <code>dConstBeta</code> : the beta parameter in the artificial
    viscosity formula. The default is 2.0. The command line option is
    <code>-beta</code>.

-   <code>dConstGamma</code> : the adiabatic index (ratio of specific
    heats) for adiabatic gas. The default is 5/3. The command line
    option is <code>-gamma</code>.

-   <code>dMeanMolWeight</code> : the mean molecular weight in amu. The
    default is 1.0. The command line option is <code>-mmw</code>.

-   <code>dGasConst</code> : Boltzmann gas constant in system units. If
    <code>dMassUnit</code> and <code>dKpcUnit</code> this is calculated
    from them. Otherwise the default value is 1.0. The command line
    option is <code>-gcnst</code>.

=== SPH Time stepping ===

-   <code>bSphStep</code> : enable SPH based timestep criteria. The
    command line option is <code>+ss</code>.

-   <code>bViscosityLimitdt</code> : limit viscosity contribution to
    Courant condition according to Balsara switch. Default is off. The
    command line option is <code>+vlim</code>.

-   <code>dEtaCourant</code> : Courant number for SPH timestep criteria.
    The default is 0.4. The command line option is <code>-etaC</code>.

-   <code>dEtauDot</code> : limit relative changes in internal energy.
    This is only applied if the internal energy is decreasing (either
    adiabatically or by cooling). The default is 0.25. The command line
    option is <code>-etau</code>.

== Input/Output options ==

-   <code>iVerbosity</code> : produce verbose diagnostic output. A
    higher argument increases the verbosity. The command line option is
    <code>-v</code>.
-   <code>bVDetails</code> : equivalent to <code>iVerbosity = 1</code>.
    The command line option is <code>+vdetails</code>.
-   <code>bBenchmark</code> : Benchmark only mode: no output or
    checkpoints are written. The command line version of this is
    <code>+bench</code>. Default is off.

-   <code>achInFile</code> : The filename of the initial conditions (in
    tipsy format). The command line version of this is <code>-I</code>.
-   <code>achOutFile</code> : The prefix of the output filenames. The
    command live version of this is <code>-o</code>. The actual outputs
    will be tipsy standard format files, with filenames of this prefix
    and a suffix of six digits (left zero-padded) of the timestep for
    that output. The log file is also prepended with this name.
-   <code>iOutInterval</code> : This determines how often to write an
    output of the simulation. The command line version of this is
    <code>-oi</code>. An output file will be written every
    <code>iOutInterval</code> timesteps, and will have the name
    <code>achOutFile.current\_timestep\_padded\_to\_six\_digits</code>.
    Output files are in tipsy standard format.
-   <code>iLogInterval</code> : This determines how often an entry will
    be made into the log file, which has the filename
    <code>achOutFile.log</code>. You can learn about the contents of the
    log files on the [[Research:ChaNGa LogFile Contents]] page. The
    command line version of this is <code>-ol</code>.
-   <code>bDoDensity</code> : Output a file of mass densities after
    writing a simulation output. The command line version is
    <code>+den</code>. Note that this differs from densities in gas
    particle output in that this is total mass, as opposed to gas mass.
    The default is on.
-   <code>bDoIOrderOutput</code> : Output arrays of the particle iOrders
    (particle unique identifiers). The command line version is
    <code>+iordout</code>. This is done by default if
    <code>bStarForm</code> or <code>bFeedback</code> is set. Otherwise,
    the default is off.
-   <code>bDoSoftOutput</code> : Output arrays of gravityational
    softenings. The command line version is <code>+softout</code>. This
    will duplicate what is in a tipsy output file. The default is off.
-   <code>bDohOutput</code> : Output arrays of SPH smoothing lengths.
    The command line version is <code>+hout</code>. This is done by
    default if there are SPH particles. The default is off.
-   <code>bDoCSound</code> : Output arrays of sound speeds. The command
    line version is <code>+csound</code>. The default is off.

== Checkpoint/Restart options ==

-   <code>iCheckInterval</code> : This determines how often to write
    checkpoint files. The command line version of this is
    <code>-oc</code>. A checkpoint is written every
    <code>iCheckInterval</code> major timesteps. The checkpoint gets
    written to a directory <code>basename.chk?</code> where "?"
    alternates between "0" and "1". After the checkpoint completes, a
    file "lastcheckpoint" is written to indicate the latest clean
    checkpoint.

-   <code>iWallRunTime</code> : Number of wall clock minutes available
    for running. The command line version of this is <code>-wall</code>.
    ChaNGa will attempt to limit its run time to less than this number
    of minutes. When time is running out, it will write a checkpoint and
    exit.

-   <code>+restart directory</code> : this is only a command line
    option. Note that if this option is given, all other command
    arguments and the parameter file will be ignored. The calculation
    will continue from the checkpoint written in <code>directory</code>
    using all parameters from that checkpoint.

If a file named <code>STOP</code> is created in the directory in which
ChaNGa is running, it will write a checkpoint and exit at the end of the
currently running major timestep.

-   <code>iStartStep</code> : Timestep at which to begin the simulation.
    The command line version is <code>-nstart</code>. This is useful if
    restarting from an output rather than a checkpoint. That is, if
    <code>iStartStep</code> is specified, then the initial conditions
    that are provided are actually <code>iStartStep/nSteps</code>
    through the simulation, and only <code>nSteps-iStartStep</code> more
    steps will be taken.

== Movie Making options ==

ChaNGa has the ability to generate movie frames on the fly in PPM
format. The interval between frames is controlled by either: \*
<code>dDumpFrameTime</code> : simulation time interval between frames.
\* <code>dDumpFrameStep</code> : number of timesteps between frames. If
neither of these options are set, the the movie outputs are disabled.

-   <code>iDirectory</code> : number of director files, each producing a
    separate movie. The command line option is <code>-idr</code>

-   <code>bLiveViz</code> : enable real-time simulation rendering. See
    [[Research:ChaNGa\#Visualization]] for details. The command line
    option is <code>+liveviz</code>.

The rendering of the frames is controlled by the .director file. See the
<code>movie/director.README</code> file in the ChaNGa distribution for
an explanation of this file.

== Model Specific Options ==

The following are options peculiar to specific types of simulations.

=== Grow Mass Options ===

Creating an equilibrium galaxy sometimes involves adiabatically growing
one component. ChaNGa has the ability to slowly grow (or shrink) the
mass of a subset of particles. \* <code>bDynGrowMass</code> : particles
which are growing are also moving, as opposed to being locked in place.
The command line option is <code>+gdm</code>. \* <code>nGrowMass</code>
: the number of particles which are growing. These are the first
particles in the input file. The command line option is
<code>-gnm</code>. \* <code>dGrowDeltaM</code> : the total growth in
mass per particle. The command line option is <code>-gmdm</code>. \*
<code>dGrowStartT</code> : simulation time at which to start growing the
particle mass. The command line option is <code>-gmst</code>. \*
<code>dGrowEndT</code> : simulation time at which to stop growing the
particle mass. The command line option is <code>-gmet</code>.
