## Kinetic Monte Carlo Algorithm

At any given time, there are a number of different photo-physical mechanisms that can occur in an organic semiconductor device under operational conditions. 
Here, each time the state of the system changes, we say that an event has occurred. 
To simulate the dynamic evolution of the system, we use the formalism of the Gillespie first reaction method (FRM) [[1]](#references) to determine which event will occur next.
In a system containing numerous excitons and polarons, there are number of different possible events that can occur, and we calculate the wait time for each possible event,

[[images/mechanisms/wait_time.png | height=46px | Event wait time equation.]],

where [[/images/mechanisms/X.png | height = 16px | X]] is a random number between 0 and 1 chosen from a uniform distribution and [[/images/mechanisms/R.png | height = 16px | R]] is the rate of the particular event. 
Each physical mechanism must have a rate equation that describes how the rate of the event changes due to the conditions in the system. 
Some mechanisms may even have multiple physical models that are commonly used to describe the process.
Below, the various exciton and polaron events that are implemented into Excimontec and their physical models are defined.

## Exciton Mechanisms

### Exciton Generation

Excitons are created randomly on donor or acceptor sites based on the generation rates specified in the parameter file.
Currently, exciton generation does not include any interference effects that can cause generation rate gradients in real devices under illumination.
For calculating the exciton generation rate,

[[images/mechanisms/R_exg.png | height=21px | Exciton generation rate equation.]]

where, [[/images/mechanisms/G.png | height = 16px | G]] is the exciton generation rate of the donor (acceptor) material and [[/images/mechanisms/V.png | height=16px | V]] is the total volume of the donor (acceptor) sites.

### Exciton Hopping

Transport of excitons from site to site can occur by two different mechanisms, Förster resonance energy transfer (FRET) [[2]](#references) or Dexter electron exchange [[3]](#references).
Under different conditions, one of the two mechanisms usually dominates, so both mechanisms do not need to be calculated for every iteration of the simulation.
Singlet excitons are generated optically and can also readily emit a photon.
Due to this property, singlet excitons can move from site to site by emitting and then absorbing a virtual photon, and this longer-range process typically dominates over the Dexter electron exchange mechanisms.
Conversely, triplet excitons have spin forbidden optical transitions, thereby making photon emission and absorption very slow processes. 
As a result, the energy transfer mechanism is negligible and the shorter-range Dexter electron exchange mechanism dominates.
With Dexter electron exchange, electrons on neighboring sites are exchanged via a charge transfer mechanism.
With the excited electron moving to the neighboring site, the exciton effectively moves.

Förster Resonance Energy Transfer (FRET):

Dexter electron exchange:

### Exciton Dissociation

Exciton dissociation proceeds by a charge transfer mechanism. 
For an exciton located on a donor site, an electron transfers from the donor site to an acceptor site. 
For an exciton located on an acceptor site, a hole transfers from the acceptor site to a donor site.
As a result, the mechanism is simulated used a charge transfer model. Excimontec implements two options for charge transfer models, the Miller-Abrahams model [[4]](#references) and the Marcus model [[5]](#references).

Miller-Abrahams Model:

Marcus Model:

### Exciton Recombination

Excitons in organic semiconductors have a finite lifetime before the excited state relaxes to the ground state.
Here, the exciton recombination rate is dictated by the exciton lifetime parameters specified in the parameter file.
As a result,

[[images/mechanisms/R_exr.png | height=50px | Exciton recombination rate equation.]],

where  [[/images/mechanisms/tau_ex.png | height = 14px | tau_ex]] is the exciton lifetime of the donor (acceptor) material.

### Exciton Intersystem Crossing and Reverse Intersystem Crossing

Singlet excitons can be converted to triplet excitons through a process called intersystem crossing, and 
triplet excitons can be converted to singlet excitons through reverse intersystem crossing.
The intersystem crossing rate of a given material is dictated by a complex series of factors including spin-orbit coupling and vibrational state coupling [[6]](#references).
Here, we ignore these details a simply define the intersystem crossing rates for donor sites 
Typically the triplet exciton state has a significantly lower energy due to electron exchange interactions. [[6]](#references)

### Exciton-Exciton Annihilation

### Exciton-Polaron Annihilation

## Polaron Mechanisms

## References

1. D. T. Gillespie, [J. Comput. Phys.](http://dx.doi.org/10.1016/0021-9991(76)90041-3) **22**, 403 (1976).

2. FRET mechanism reference

3. Dexter mechanism reference

4. Miller-Abrahams model reference

5. Marcus model reference

6. Köhler 2009 review reference