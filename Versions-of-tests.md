Tests versions and reference experiments
----------------------------------------

Reminder: `davai-new_xp <IAL branch to be tested> -v <DAVAI-tests version>`

---

| _What to test_ | Basis of the dev | Nominal tests version |
|:-----------------|:-----------------|:---------------------|
| Branch on top of `CY50` | `CY50` | `DV50`  | 
| | | ! **Requires `module load davai/1.1.11`** ! |
| | | ! **On ECMWF Atos, also _temporarily_ requires `export GMKFILE=OMPIIFCI2302DP.AA` in your `.bash_profile`** ! |
| `CY50` construction branch | `CY49T2_R1.xx` | `DV50_dev` |
| Branch on top of `CY49T2` | `CY49T2` | `DV49T2` |
| Branch on top of `CY49T1_op0.03` | `CY49T1_op0.03` | `DV49T1_op0.03` |
| Branch on top of `CY49T1_op0.02` | `CY49T1_op0.02` | `DV49T1_op0.02-4` |
| Branch on top of `CY49T1` | `CY49T1` | `DV49T1` |
||||
| Branch on top of `CY49T0_bf.02` | `CY49T0_bf.02` | `DV49T0_bf.02` |
||||
| Branch on top of `CY48T3_bf.02` | `CY48T3_bf.02` | `DV48T3_bf.02-1` |
| Branch on top of `CY48T1_op1.16` | `CY48T1_op1.16` | `DV48T1_op1.16` |
| Branch on top of `CY48T1_op1.15` | `CY48T1_op1.15` | `DV48T1_op1.15` |
| Branch on top of `CY48T1_op1.12` | `CY48T1_op1.12` | `DV48T1_op1.12-1` |


The reference XP for each version is registered in the config file.

---

NOTE: the new recommended version of `DAVAI-env` is >= `1.1.2`.
To use it:
* on _belenos_:
  - `module use ~mary/public/modulefiles`
  - `module load davai`
* on Atos/bologna:
  - `module use ~rm9/public/modulefiles`
  - `module load davai`

cf. https://github.com/ACCORD-NWP/DAVAI-env#installation