Welcome to the lammps-data-file wiki!

This project aims to determine force field parameters using UFF and UFF4MOF force fields for metal-organic frameworks (MOFs). The parameters are then used to generate Lammps input files for various molecular mechanics simulations.

As a source of MOF structures, CoRE database [1] can be used to obtain cif files. For a large portion of the database point charges have been assigned by Sholl group [2]. Also, different force field performances have been tested by Smit group and a Lammps interface has been generated to assign force field parameters for MOFs [4]. 


[1]: http://pubs.acs.org/doi/abs/10.1021/cm502594j "CoRE database"
[2]: http://pubs.acs.org/doi/abs/10.1021/acs.chemmater.5b03836 "CoRE point charges"
[3]: http://pubs.acs.org/doi/abs/10.1021/acs.jpclett.6b02532 "Lammps interface by Boyd et al."
[4]: https://github.com/peteboyd/lammps_interface