## Kinetic Monte Carlo Algorithm

At any given time, there are a number of different photo-physical mechanisms that can occur in an organic semiconductor device under operational conditions. 
Here, each time the state of the system changes, we say that an event has occurred. 
To simulate the dynamic evolution of the system, we use the formalism of the Gillespie first reaction method (FRM) [[1]](#references) to determine which event will occur next.
In a system containing numerous excitons and polarons, there are number of different possible events that can occur, and we calculate the wait time for each possible event,

[[images/mechanisms/wait_time.png | height=46px | Event wait time equation.]],

where X is a random number between 0 and 1 chosen from a uniform distribution and R is the rate of the particular event. 
Each physical mechanism must have a rate equation that describes how the rate of the event changes due to the conditions in the system. 
Some mechanisms may even have multiple physical models that are commonly used to describe the process.
Below, the various exciton and polaron events that are implemented into Excimontec and their physical models are defined.

## Exciton Mechanisms

### Exciton Generation

Excitons are created randomly on donor or acceptor sites based on the generation rates specified in the parameter file.
Currently, exciton generation does not include any interference effects that can cause generation rate gradients in real devices under illumination.
For calculating exciton generation rate on donor sites,

[[images/mechanisms/R_exg-d.png | height=21px | Exciton generation rate equation for donor sites.]]

and on acceptor sites,

[[/images/mechanisms/R_exg-a.png| height=21px | Exciton generation rate equation for acceptor sites.]]

where, [[/images/mechanisms/G_d(a).png | height = 21px | G_d(a)]] is the exciton generation rate of the donor (acceptor) material and [[/images/mechanisms/V_d(a).png | height=21px | V_d(a)]] is the total volume of the donor (acceptor) sites.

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
As a result, for donor excitons,

[[images/mechanisms/R_exr-d.png | height=50px | Exciton recombination rate equation for donor sites.]],

and for acceptor excitons,

[[images/mechanisms/R_exr-a.png | height=50px | Exciton recombination rate equation for acceptor sites.]],

where  [[/images/mechanisms/tau_ex-d(a).png | height = 21px | tau_ex,d(a)]] is the exciton lifetime of donor (acceptor) material.

### Exciton Intersystem Crossing

### Exciton-Exciton Annihilation

### Exciton-Polaron Annihilation

## Polaron Mechanisms

## References

1. D. T. Gillespie, [J. Comput. Phys.](http://dx.doi.org/10.1016/0021-9991(76)90041-3) **22**, 403 (1976).

2. FRET mechanism reference

3. Dexter mechanism reference

4. Miller-Abrahams model reference

5. Marcus model reference