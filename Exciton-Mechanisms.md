## Exciton Generation

Excitons are created randomly on donor or acceptor sites based on the generation rates specified in the parameter file.
Currently, exciton generation does not include any interference effects that can cause generation rate gradients in real devices under illumination.
For calculating the exciton generation rate,

[[images/mechanisms/R_exg.png | height=22px | Exciton generation rate equation]]

where, [[/images/mechanisms/G.png | height = 15px | G]] is the exciton generation rate of the material and [[/images/mechanisms/V.png | height=15px | V]] is the total volume of the material in the lattice.

## Exciton Hopping

Transport of excitons from site to site can occur by two different mechanisms, Förster resonance energy transfer (FRET) [[1]](#references) or Dexter electron exchange [[2]](#references).
Under different conditions, one of the two mechanisms usually dominates, so both mechanisms do not need to be calculated for every iteration of the simulation.
Singlet excitons are generated optically and can also readily emit a photon.
Due to this property, singlet excitons can move from site to site by emitting and then absorbing a virtual photon, and this longer-range process typically dominates over the Dexter electron exchange mechanisms.
Conversely, triplet excitons have spin forbidden optical transitions, thereby making photon emission and absorption very slow processes. 
As a result, the energy transfer mechanism is negligible and the shorter-range Dexter electron exchange mechanism dominates.
With Dexter electron exchange, electrons on neighboring sites are exchanged via a charge transfer mechanism.
With the excited electron moving to the neighboring site, the exciton effectively moves.

### Förster Resonance Energy Transfer (FRET)

The rate for FRET-based exciton hopping is defined

[[images/mechanisms/R_fret.png | height=58px | Exciton FRET hopping rate equation]],

where [[/images/mechanisms/R_0,s.png | height = 21px | R_0,s]] is the singlet hopping rate prefactor and [[/images/mechanisms/d_ij.png | height = 21px | d_ij]] is the distance between site i and site j. In addition,

[[/images/mechanisms/deltaE_fret.png | height = 22px | deltaE_fret]],

where [[/images/mechanisms/E_s.png | height = 19px | E_s]] is the energy of the singlet state for a given site, and 

[[/images/mechanisms/E_s_equation.png | height = 19px | Singlet exciton energy equation]],

where [[/images/mechanisms/E_homo.png | height = 18px | E_HOMO]] is the highest occupied molecular orbital energy, [[/images/mechanisms/E_lumo.png | height = 18px | E_LUMO]] is the lowest unoccupied molecular orbital energy, and [[/images/mechanisms/E_b.png | height = 18px | E_B]] is the exciton binding energy. And finally, the Boltzmann activation function,

[[/images/mechanisms/f_B.png | height = 65px | f_B]],

where [[/images/mechanisms/k_b.png | height = 18px | k_B]] is the Boltzmann constant and [[/images/mechanisms/T.png | height = 15px | T]] is the temperature.

### Dexter Electron Exchange

The rate for Dexter-based exciton hopping is defined

[[images/mechanisms/R_dex.png | height=23px | Exciton Dexter hopping rate equation]],

where [[/images/mechanisms/R_0,t.png | height = 21px | R_0,t]] is the triplet hopping rate prefactor and [[/images/mechanisms/gamma_t.png | height = 16px | gamma_t]] is the triplet localization parameter. In addition, 

[[/images/mechanisms/deltaE_dex.png | height = 23px | deltaE_dex]],

where [[/images/mechanisms/E_t.png | height = 19px | E_t]] is the energy of the triplet state for a given site, and 

[[/images/mechanisms/E_t_equation.png | height = 20px | Triplet exciton energy equation]],

where [[images/mechanisms/deltaE_st.png | height=16px | delta E_st]] is the singlet-triplet splitting energy.

## Exciton Dissociation

Exciton dissociation is essentially a transition from an exciton state to a charge-transfer (CT) state that spans the donor-acceptor interface. 
The event proceeds by a charge transfer mechanism. 
For an exciton located on a donor site, an electron transfers from the donor site to an acceptor site. 
For an exciton located on an acceptor site, a hole transfers from the acceptor site to a donor site.
As a result, the mechanism is simulated used a charge transfer model. 
Excimontec implements two options for charge transfer models, the Miller-Abrahams phonon-assisted tunneling model [[3]](#references) and a simplified Marcus model [[4]](#references) that implements a polaronic mechanism.

Regardless of the model used, the driving force for this transition depends on the energies of the initial final states. For singlet excitons,

[[images/mechanisms/deltaE_exd,s.png | height=23px | Singlet exciton dissociation energy change]],

and for triplet excitons,

[[images/mechanisms/deltaE_exd,t.png | height=23px | Triplet exciton dissociation energy change]].

In both cases, [[images/mechanisms/E_ct.png | height=20px | E_CT]] is the energy of the CT state between site i and site j, defined

[[images/mechanisms/E_ct_equation.png | height=22px | charge-transfer state energy equation]],

where [[images/mechanisms/E_b,ct.png | height=18px | E_b,ct]] is the electrostatic binding energy of the CT state. [[images/mechanisms/E_c.png | height=20px | E_C]] is the electrostatic potential of a polaron interacting with other polarons in the system, [[images/mechanisms/e.png | height=10px | e]] is the elementary charge constant, [[images/mechanisms/d_ij_vec.png | height=20px | d_ij vector]] is the charge-transfer state dipole displacement vector, and [[images/mechanisms/F_vec.png | height=15px | F vector]] is the electric field vector. 
Under the default settings, the CT state electrostatic binding energy is defined,

[[images/mechanisms/E_b,ct_equation.png | height=52px | E_B,CT for d_ij]],

where [[images/mechanisms/epsilon.png | height=10px | epsilon]] is the relative dielectric constant of the material and [[images/mechanisms/epsilon_0.png | height=14px | epsilon_0]] is the vacuum permittivity constant. 
In addition, the polaron electrostatic potential function is defined,

[[images/mechanisms/E_c_equation.png | height=52px | E_C]],

and sums up the interactions between the newly placed polaron on site k having charge ([[images/mechanisms/q_k.png | height=10px | q_k]]) with all other polarons in the simulation where the distance between site k and site l ([[images/mechanisms/d_ik.png | height=10px | d_ik]]) is less than the Coulomb cutoff radius ([[images/mechanisms/r_c,cut.png | height=10px | r_c,cut]]).

However, one can also enable the Gaussian polaron delocalization model [[5]](#references) to reduce the CT state binding energy. 
With this model enabled, 

[[images/mechanisms/E_b,ct,d_equation.png | height=61px | E_B,CT,d for d_ij]],

where [[images/mechanisms/sigma_p.png | height=14px | sigma_p]] is the polaron delocalization length.
The Gaussian polaron delocalization model also modifies the polaron electrostatic potential function, so that

[[images/mechanisms/E_c,d_equation.png | height=63px | E_C,d]],

### Miller-Abrahams Model

The rate of singlet exciton dissociation using a Miller-Abrahams-based model is defined,

[[images/mechanisms/R_exd_ma_s.png | height=23px | Miller-Abrahams singlet exciton dissociation rate equation]],

where [[images/mechanisms/R_0,exd.png | height=20px | R_0,exd]] is the exciton dissociation rate prefactor, [[images/mechanisms/gamma_s.png | height=16px | gamma_s]] is the singlet localization parameter.
For triplet exciton dissociation,

[[images/mechanisms/R_exd_ma_t.png | height=23px | Miller-Abrahams triplet exciton dissociation rate equation]],

### Simplified Marcus Model

## Exciton Recombination

Excitons in organic semiconductors have a finite lifetime before the excited state relaxes to the ground state.
Here, the exciton recombination rate is dictated by the exciton lifetime parameters specified in the parameter file.
As a result,

[[images/mechanisms/R_exr.png | height=52px | Exciton recombination rate equation]],

where  [[/images/mechanisms/tau_ex.png | height = 14px | tau_ex]] is the exciton lifetime of the material.

## Exciton Intersystem Crossing and Reverse Intersystem Crossing

Singlet excitons can be converted to triplet excitons through a process called intersystem crossing, and 
triplet excitons can be converted to singlet excitons through reverse intersystem crossing.
The intersystem crossing rate of a given material is dictated by a complex series of factors including spin-orbit coupling and vibrational state coupling [[6]](#references).
Here, we ignore these details a simply define the intersystem crossing rate ([[images/mechanisms/R_isc.png | height=16px | Singlet exciton intersystem crossing rate.]]) for the material in the parameter file.

Typically, the triplet exciton state has a significantly lower energy due to electron exchange interactions. [[6]](#references)
This energy difference is often called the singlet-triplet splitting energy ([[images/mechanisms/deltaE_st.png | height=16px | delta E_st]]) and is specified in the parameter file.
As a result of this energy difference, there is a barrier for the reverse intersystem crossing mechanism.
Reverse intersystem crossing can then be thermally activated and the rate can be calculated,

[[images/mechanisms/R_risc.png | height=55px | Triplet exciton reverse intersystem crossing rate]]

## Exciton-Exciton Annihilation

## Exciton-Polaron Annihilation

## References

1. T. Förster, [Ann. Phys.](https://doi.org/10.1002/andp.19484370105) **437**, 55 (1948).

2. D. L. Dexter, [J. Chem. Phys.](https://doi.org/10.1063/1.1699044) **21**, 836 (1953).

3. A. Miller and E. Abrahams, [Phys. Rev.](https://doi.org/10.1103/PhysRev.120.745) **120**, 745 (1960).

4. R. A. Marcus, [J. Chem. Phys.](https://doi.org/10.1063/1.1742723) **24**, 966 (1956).

5. A. G. Gagorik, J. W. Mohin, T. Kowalewski, and G. R. Hutchison, [Adv. Funct. Mater,](https://doi.org/10.1002/adfm.201402332) **25**, 1996 (2015).

6. A. Köhler and H. Bässler, [Mat. Sci. Eng. R](https://doi.org/10.1016/j.mser.2009.09.001) **66**, 71 (2009).