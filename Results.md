# UFF4MOF Test Results
Thermal flux have been calculate for three MOFs (HKUST-1, IRMOF-1, IRMOF-10) for different configurations. Initially the structure files for all MOFs given in SI by [Smit et al.] have been used to predict thermal conductivity. Then, the *[lammps_interface]* code has been used to create Lammps data files for HKUST-1 and IRMOF-1. For HKUST-1 charges from [Smit et al.] have been used to generate 2x2x2 and 3x3x3 packing as well.
## HKUST-1 Results
|MOF           |Source            |Charge|Packing|
|:-------------|:-----------------|-----:|------:|
|HKUST-1       |[Smit et al.]     |-     |1x1x1  |
|HKUST-1_ddec  |[Smit et al.]     |DDEC  |1x1x1  |
|HKUST-1_qeq   |[Smit et al.]     |QEQ   |1x1x1  |
|CuBTC-111     |[lammps_interface]|-     |1x1x1  |
|CuBTC-222     |[lammps_interface]|-     |2x2x2  |
|CuBTC-222-DDEC|[lammps_interface]|DDEC  |2x2x2  |
|CuBTC-222-QEQ |[lammps_interface]|QEQ   |2x2x2  |
|CuBTC-333     |[lammps_interface]|-     |3x3x3  |
|CuBTC-333-DDEC|[lammps_interface]|DDEC  |3x3x3  |
|CuBTC-333-QEQ |[lammps_interface]|QEQ   |3x3x3  |

### 1x1x1
![alt_text][CuBTC-111-kt]

### 2x2x2
![alt_text][CuBTC-222-kt]

### 3x3x3
![alt_text][CuBTC-333-kt]

### 4x4x4
![alt_text][CuBTC-444-kt]


## IRMOF-1 Results

|MOF           |Source            |Charge|Packing|
|:-------------|:-----------------|-----:|------:|
|IRMOF-1       |[Smit et al.]     |-     |1x1x1  |
|IRMOF-1_ddec  |[Smit et al.]     |DDEC  |1x1x1  |
|IRMOF-1_qeq   |[Smit et al.]     |QEQ   |1x1x1  |
|IRMOF-1-111   |[lammps_interface]|-     |1x1x1  |
|IRMOF-1-222   |[lammps_interface]|-     |2x2x2  |

![alt_text][IRMOF-1-kt]


## IRMOF-10 Results
|MOF           |Source            |Charge|Packing|
|:-------------|:-----------------|-----:|------:|
|IRMOF-10      |[Smit et al.]     |-     |1x1x1  |
|IRMOF-10_ddec |[Smit et al.]     |DDEC  |1x1x1  |
|IRMOF-10_qeq  |[Smit et al.]     |QEQ   |1x1x1  |

![alt_text][IRMOF-10-kt]

-----------------------------------------------------------------------
[Smit et al.]: http://pubs.acs.org/doi/abs/10.1021/acs.jpclett.6b02532
[lammps_interface]: https://github.com/peteboyd/lammps_interface
[CuBTC-111-kt]: https://goo.gl/CWTGe5
[CuBTC-222-kt]: https://goo.gl/74ugoW
[CuBTC-333-kt]: https://goo.gl/dQCzMJ
[CuBTC-444-kt]: https://goo.gl/Z47cvw
[IRMOF-1-kt]:   https://goo.gl/4Pmzpg
[IRMOF-10-kt]:  https://goo.gl/htPtu8