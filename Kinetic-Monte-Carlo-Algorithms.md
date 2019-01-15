At any given time, there are a number of different photo-physical mechanisms that can occur in an organic semiconductor device under operational conditions. 
Excitons and polarons can move, split, recombine, etc. 
In a KMC simulation, each time the state of the system changes in any way, we say that an event has occurred. 
The goal of a KMC simulation is to simulate the evolution of the system over time, one event at a time, to determine how system changes over time or to gather statistics about the steady state behavior.

### First Reaction Method

Here, the formalism of the Gillespie first reaction method (FRM) [[1]](#references) is implemented to determine which event will occur next.
In a system containing numerous excitons and polarons, there are number of different possible events that can occur at any given time.
To determine when each will occur, the wait time for each possible event is calculated,

[[images/mechanisms/wait_time.png | height=46px | Event wait time equation.]],

where [[/images/mechanisms/X.png | height = 15px | X]] is a random number between 0 and 1 chosen from a uniform distribution and [[/images/mechanisms/R.png | height = 15px | R]] is the rate of the particular event. 
With the wait time calculated for all possible events, the event with the shortest wait time is executed.
An extension of this method is the assumption that the majority of excitons and polarons are independent and that the calculated events can be put into a sorted schedule queue to be executed one by one as their scheduled time comes. 
After each iteration, only a small number of newly disabled events must be removed from the queue and only a small number of newly enabled events must be calculated and added to the queue.
As a result, all possible events do not need to be recalculated after each iteration.

### BKL Algorithm

One also does not need to store all possible events for each exciton or polaron since only one of them will be executed before calculating the next event for that exciton or polaron. 
To efficiently determine the chosen event among many possibilities for a single exciton or polaron, the Bortz-Kalos-Lebowitz algorithm is used [[2]](#references).
Instead of drawing a random number to calculate the wait time for each possible mechanism, the event can be chosen with only a single random number.
One first calculates the rates for all possible ([[/images/mechanisms/N.png | height = 15px | N]]) events, places them in an array, and adds them up,

[[images/mechanisms/R_sum_equation.png | height=66px | Sum of all event rates.]],

One then generates a single random number, [[/images/mechanisms/X.png | height = 15px | X]], and then finds the smallest event index ([[/images/mechanisms/i=n.png | height = 13px | i=n]]) such that,

[[images/mechanisms/R_sum_condition.png | height=62px | Condition for selecting the event.]],

The [[/images/mechanisms/n_th.png | height = 17px | nth]] event becomes the selected event, and the wait time for the event is calculated using [[/images/mechanisms/R_sum.png | height = 18px | R_sum]].
With the BKL algorithm, the event queue remains relatively small since only one event is queued per exciton or polaron in the simulation.

### Event Recalculation Options

However, polarons specifically have long-range electrostatic interactions with each other, and their events are not truly completely independent.
The motion of one or several polarons can modify the electrostatic potential landscape, which should have an impact on the next event of other nearby polarons.
When using the first-reaction method, this impact is ignored to save computing time.
If one wants to check the significance of this simplifying assumption, the full recalculation algorithm is also implemented and can be enabled in the parameter file.
With the full recalculation method, all events for all excitons and polarons are recalculated after each iteration of the simulation, thereby ensuring that the next event takes into full consideration all changes to the system.

As an alternative, a selective recalculation method is also implemented that allows users to selectively update the events of all objects near the previous event within a user defined cutoff radius [[3]](#references). 
By choosing the optimal recalculation cutoff radius in the parameter file, users can ensure that there is minimal impact from the simplifying assumptions of the first-reaction method, while also saving considerable computational time relative to the full recalculation method.

Regardless of the event queue updating algorithm used, each physical mechanism must have a rate equation that describes how the rate of the event changes due to the conditions in the system. 
Some mechanisms may even have multiple physical models that are commonly used to describe the process.
Next, the various exciton and polaron events that are implemented into Excimontec and their physical models are defined.

Return to [[Home]]

Onward to [[Exciton Mechanisms]]
``
Onward to [[Polaron Mechanisms]]

## References

1. D. T. Gillespie, [J. Comput. Phys.](https://doi.org/10.1016/0021-9991(76)90041-3) **22**, 403 (1976).

2. A. B. Bortz, M. H. Kalos, and J. L. Lebowitz, [J. Comput. Phys.](https://doi.org/10.1016/0021-9991(75)90060-1) **17**, 10 (1975).

3. M. C. Heiber and A. Dhinojwala, [J. Chem. Phys.](https://doi.org/10.1063/1.4731698) **137**, 014903 (2012).
