# Lammps force field tests

## Smit SI data files
- HKUST-1
  - no charge
  - qeq
  - ddec
- IRMOF-1
  - no charge
  - qeq
  - ddec
- IRMOF-10
  - no charge
  - qeq
  - ddec
## Lammps data from cif using lammps_interface
- HKUST-1
  - 1 x 1 x 1
  - 2 x 2 x 2
- IRMOF-1
  - 1 x 1 x 1
  - 2 x 2 x 2

## Charges
|Atom Type|HKUST-1 (ddec)|HKUST-1 (qeq)|IRMOF-1 (ddec)|IRMOF-1 (qeq)|
|:--------|:-------------|:------------|:-------------|:------------|
|C_R      |1:        mix |3:        mix|1:         mix|4:        mix|
|Cu4+2    |2:     0.87890|2:    0.63081|              |             |
|H_       |3:     0.13538|4:    0.17744|2:     0.12660|5:    0.16514|
|O_2      |4:    -0.53193|1:   -0.47531|3:    -0.53938|3:   -0.46786|
|O_3_f    |              |             |4:    -1.03367|2:   -0.23162|
|Zn3f2    |              |             |5:     0.95676|1:    0.45797|

Carbon charges:

|Atom Type|HKUST-1 (ddec)|HKUST-1 (qeq)|IRMOF-1 (ddec)|IRMOF-1 (qeq)|
|:--------|:-------------|:------------|:-------------|:------------|
|C1       |      -0.09685|     -0.13435|      -0.10308|     -0.14130|
|C2       |       0.61036|      0.61648|       0.57679|      0.59404|
|C3       |      -0.02448|     -0.02435|      -0.01064|      0.02729|
 
The carbon types are defined arbitrarily here, and I have not checked whether they correspond to the same type of carbon among different structures. They are likely to be same type just by looking at the charges.

### IRMOF-1 Results
| MOF     | no charge |  qeq  |
|---------|:---------:|------:|
| HKUST-1 |           |       |
| IRMOF-1 |           |       |
| IROF-10 |           |       |

### HKUST-1 Results