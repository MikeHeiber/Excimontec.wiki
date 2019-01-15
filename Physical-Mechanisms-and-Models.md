## Kinetic Monte Carlo Algorithms

At any given time, there are a number of different photo-physical mechanisms that can occur in an organic semiconductor device under operational conditions. 
Here, each time the state of the system changes, we say that an event has occurred. 
To simulate the dynamic evolution of the system, we use the formalism of the Gillespie first reaction method (FRM) [[1]](#references) to determine which event will occur next.
In a system containing numerous excitons and polarons, there are number of different possible events that can occur at any given time.
To determine when each will occur, the wait time for each possible event is calculated,

[[images/mechanisms/wait_time.png | height=46px | Event wait time equation.]],

where [[/images/mechanisms/X.png | height = 15px | X]] is a random number between 0 and 1 chosen from a uniform distribution and [[/images/mechanisms/R.png | height = 15px | R]] is the rate of the particular event. 
With the wait time calculated for all possible events, the event with the shortest wait time is executed.
An extension of this method is the assumption that the majority of excitons and polarons are independent and that the calculated events can be put into a sorted schedule queue to be executed one by one as their scheduled time comes. 
After each iteration, only a small number of newly disabled events must be removed from the queue and only a small number of newly enabled events must be calculated and added to the queue.
As a result, all possible events do not need to be recalculated after each iteration.

One also does not need to store all possible events for each exciton or polaron since only one of them will be executed before calculating the next event for that exciton or polaron. 
To efficiently determine the chosen event among many possibilities for a single exciton or polaron, the Bortz-Kalos-Lebowitz algorithm is used [[2]](#references).
Instead of drawing a random number to calculate the wait time for each possible mechanism, the event can be chosen with only a single random number.
One first calculates the rates for all possible ([[/images/mechanisms/N.png | height = 15px | N]]) events, places them in an array, and adds them up,

[[images/mechanisms/R_sum_equation.png | height=66px | Sum of all event rates.]],

One then generates a single random number, [[/images/mechanisms/X.png | height = 15px | X]], and then finds the smallest event index ([[/images/mechanisms/i=n.png | height = 13px | i=n]]) such that,

[[images/mechanisms/R_sum_condition.png | height=62px | Condition for selecting the event.]],

The [[/images/mechanisms/n_th.png | height = 17px | nth]] event becomes the selected event, and the wait time for the event is calculated using [[/images/mechanisms/R_sum.png | height = 18px | R_sum]].
With the BKL algorithm, the event queue remains relatively small since only one event is queued per exciton or polaron in the simulation.

However, polarons specifically have long-range electrostatic interactions with each other, and their events are not truly completely independent.
The motion of one or several polarons can modify the electrostatic potential landscape, which should have an impact on the next event of other nearby polarons.
When using the first-reaction method, this impact is ignored to save computing time.
If one wants to check the significance of this simplifying assumption, the full recalculation algorithm is also implemented and can be enabled in the parameter file.
With the full recalculation method, all events for all excitons and polarons are recalculated after each iteration of the simulation, thereby ensuring that the next event takes into full consideration all changes to the system.

As an alternative, a selective recalculation method is also implemented that allows users to selectively update the events of all objects near the previous event within a user defined cutoff radius [[3]](#references). 
By choosing the optimal recalculation cutoff radius in the parameter file, users can ensure that there is minimal impact from the simplifying assumptions of the first-reaction method, while also saving considerable computational time relative to the full recalculation method.

Regardless of the event queue updating algorithm used, each physical mechanism must have a rate equation that describes how the rate of the event changes due to the conditions in the system. 
Some mechanisms may even have multiple physical models that are commonly used to describe the process.
Below, the various exciton and polaron events that are implemented into Excimontec and their physical models are defined.

## Exciton Mechanisms

### Exciton Generation

Excitons are created randomly on donor or acceptor sites based on the generation rates specified in the parameter file.
Currently, exciton generation does not include any interference effects that can cause generation rate gradients in real devices under illumination.
For calculating the exciton generation rate,

[[images/mechanisms/R_exg.png | height=24px | Exciton generation rate equation.]]

where, [[/images/mechanisms/G.png | height = 15px | G]] is the exciton generation rate of the material and [[/images/mechanisms/V.png | height=15px | V]] is the total volume of the material in the lattice.

### Exciton Hopping

Transport of excitons from site to site can occur by two different mechanisms, Förster resonance energy transfer (FRET) [[4]](#references) or Dexter electron exchange [[5]](#references).
Under different conditions, one of the two mechanisms usually dominates, so both mechanisms do not need to be calculated for every iteration of the simulation.
Singlet excitons are generated optically and can also readily emit a photon.
Due to this property, singlet excitons can move from site to site by emitting and then absorbing a virtual photon, and this longer-range process typically dominates over the Dexter electron exchange mechanisms.
Conversely, triplet excitons have spin forbidden optical transitions, thereby making photon emission and absorption very slow processes. 
As a result, the energy transfer mechanism is negligible and the shorter-range Dexter electron exchange mechanism dominates.
With Dexter electron exchange, electrons on neighboring sites are exchanged via a charge transfer mechanism.
With the excited electron moving to the neighboring site, the exciton effectively moves.

**Förster Resonance Energy Transfer (FRET):**

[[images/mechanisms/R_fret.png | height=62px | Exciton FRET hopping rate equation.]],

where [[/images/mechanisms/R_0,s.png | height = 21px | R_0,s]] is the singlet hopping rate prefactor, [[/images/mechanisms/d_ij.png | height = 21px | d_ij]] is the distance between site i and site j.

[[/images/mechanisms/deltaE_fret.png | height = 24px | deltaE_fret]],

where [[/images/mechanisms/E_s.png | height = 22px | E_s]] is the energy of the singlet state for a given site.
And finally, the Boltzmann activation function,

[[/images/mechanisms/f_B.png | height = 60px | f_B]],

where [[/images/mechanisms/k_b.png | height = 18px | k_B]] is the Boltzmann constant and [[/images/mechanisms/T.png | height = 15px | T]] is the temperature.

**Dexter electron exchange:**

[[images/mechanisms/R_dex.png | height=25px | Exciton Dexter hopping rate equation.]],

where [[/images/mechanisms/R_0,t.png | height = 21px | R_0,t]] is the triplet hopping rate prefactor and [[/images/mechanisms/gamma_ex.png | height = 21px | gamma_t]] is the triplet localization parameter.

[[/images/mechanisms/deltaE_dex.png | height = 24px | deltaE_dex]],

where [[/images/mechanisms/E_t.png | height = 22px | E_t]] is the energy of the triplet state for a given site.

### Exciton Dissociation

Exciton dissociation at a donor-acceptor interface proceeds by a charge transfer mechanism. 
For an exciton located on a donor site, an electron transfers from the donor site to an acceptor site. 
For an exciton located on an acceptor site, a hole transfers from the acceptor site to a donor site.
As a result, the mechanism is simulated used a charge transfer model. 
Excimontec implements two options for charge transfer models, the Miller-Abrahams phonon-assisted tunneling model [[6]](#references) and a simplified Marcus model [[7]](#references) that implements a polaronic mechanism.

Miller-Abrahams Model:



Simplified Marcus Model:

### Exciton Recombination

Excitons in organic semiconductors have a finite lifetime before the excited state relaxes to the ground state.
Here, the exciton recombination rate is dictated by the exciton lifetime parameters specified in the parameter file.
As a result,

[[images/mechanisms/R_exr.png | height=50px | Exciton recombination rate equation.]],

where  [[/images/mechanisms/tau_ex.png | height = 14px | tau_ex]] is the exciton lifetime of the material.

### Exciton Intersystem Crossing and Reverse Intersystem Crossing

Singlet excitons can be converted to triplet excitons through a process called intersystem crossing, and 
triplet excitons can be converted to singlet excitons through reverse intersystem crossing.
The intersystem crossing rate of a given material is dictated by a complex series of factors including spin-orbit coupling and vibrational state coupling [[8]](#references).
Here, we ignore these details a simply define the intersystem crossing rate ([[images/mechanisms/R_isc.png | height=16px | Singlet exciton intersystem crossing rate.]]) for the material in the parameter file.

Typically, the triplet exciton state has a significantly lower energy due to electron exchange interactions. [[8]](#references)
This energy difference is often called the singlet-triplet splitting energy ([[images/mechanisms/deltaE_st.png | height=16px | Singlet-triplet splitting energy.]]) and is specified in the parameter file.
As a result of this energy difference, there is a barrier for the reverse intersystem crossing mechanism.
Reverse intersystem crossing can then be thermally activated and the rate can be calculated,

[[images/mechanisms/R_risc.png | height=52px | Triplet exciton reverse intersystem crossing rate.]]

### Exciton-Exciton Annihilation

### Exciton-Polaron Annihilation

## Polaron Mechanisms

## References

1. D. T. Gillespie, [J. Comput. Phys.](https://doi.org/10.1016/0021-9991(76)90041-3) **22**, 403 (1976).

2. A. B. Bortz, M. H. Kalos, and J. L. Lebowitz, [J. Comput. Phys.](https://doi.org/10.1016/0021-9991(75)90060-1) **17**, 10 (1975).

3. M. C. Heiber and A. Dhinojwala, [J. Chem. Phys.](https://doi.org/10.1063/1.4731698) **137**, 014903 (2012).

4. T. Förster, [Ann. Phys.](https://doi.org/10.1002/andp.19484370105) **437**, 55 (1948).

5. D. L. Dexter, [J. Chem. Phys.](https://doi.org/10.1063/1.1699044) **21**, 836 (1953).

6. A. Miller and E. Abrahams, [Phys. Rev.](https://doi.org/10.1103/PhysRev.120.745) **120**, 745 (1960).

7. R. A. Marcus, [J. Chem. Phys.](https://doi.org/10.1063/1.1742723) **24**, 966 (1956).

8. A. Köhler and H. Bässler, [Mat. Sci. Eng. R](https://doi.org/10.1016/j.mser.2009.09.001) **66**, 71 (2009).