# Physical Mechanisms

At any given time, there are a number of different photophysical mechanisms that can occur in an organic semiconductor device under operational conditions. 
Here, each time the state of the system changes, we say that an event has occurred. 
To simulate the dynamic evolution of the system, we use the formalism of the Gillespie first reaction method (FRM) [[1]](#references) to determine which event will occur next.
In a system containing numerous excitons and polarons, there are number of different possible events that can occur, and we calculate the wait time for each possible event,

[[images/mechanisms/wait_time.png | height=46px | Event wait time equation.]]

where X is a random number between 0 and 1 chosen from a uniform distribution and R is the rate of the particular event.

## Excitons

### Exciton Generation

Excitons are created randomly on donor or acceptor sites based on the specified generation rate.
Generation does not include any interference effects that can cause generate rate gradients in real devices under illumination.
For calculating exciton generation rate on donor sites,

[[images/mechanisms/R_exg-d.png | height=21px | Exciton generation rate equation for donor sites.]]

and on acceptor sites,

[[/images/mechanisms/R_exg-a.png| height=21px | Exciton generation rate equation for acceptor sites.]]

where, [[/images/mechanisms/G_d(a).png | height = 21px | G_d(a)]] is the exciton generation rate of the donor (acceptor) material and [[/images/mechanisms/V_d(a).png | height=21px | V_d(a)]] is the total volume of the donor (acceptor) sites.

### Exciton Dissociation

Exciton dissociation proceeds by a charge transfer mechanism. 
For an exciton located on a donor site, an electron transfers from the donor site to an acceptor site. 
For an exciton located on an acceptor site, a hole transfers from the acceptor site to a donor site.
As a result, the mechanism is simulated used a charge transfer model.

Miller-Abrahams Model

Marcus Model

### Exciton Hopping

Förster Resonance Energy Transfer (FRET)

Dexter electron exchange

### Exciton Recombination

Excitons in organic semiconductors have a finite lifetime before the excited state relaxes to the ground state.


[[images/mechanisms/R_exr-d.png | height=50px | Exciton recombination rate equation for donor sites.]]

### Exciton Intersystem Crossing

### Exciton-Exciton Annihilation

### Exciton-Polaron Annihilation

## References

1. D. T. Gillespie, [J. Comput. Phys.](http://dx.doi.org/10.1016/0021-9991(76)90041-3) **22**, 403 (1976).