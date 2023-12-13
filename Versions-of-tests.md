Tests versions and reference experiments
----------------------------------------

Reminder: `davai-new_xp <IAL branch to be tested> -v <DAVAI-tests version>`

---

| _What to test_ | Basis of the dev | Nominal tests version |
|:-----------------|:-----------------|:---------------------|
| Contributions to `CY49T1` | `CY49T0` | `DV49T0` |
| Contributions to `CY49T1` (running tests at ECMWF) | `CY49T0_bf.00` | `DV49T0_bf.00` |
| Branch on top of `CY49T0_to_T1.07` | `CY49T0_to_T1.07` | `DV49T0_to_T1.07` |
| Branch on top of `CY49T0_to_T1.08` | `CY49T0_to_T1.08` | `DV49T0_to_T1.08` |
||||
| Branch on top of `CY49T0_bf.01` | `CY49T0_bf.01` | `DV49T0_bf.01` |
| Branch on top of `CY49T0_bf.02` | `CY49T0_bf.02` | `DV49T0_bf.02` |
||||
| Branch on top of `CY48T3_bf.02` | `CY48T3_bf.02` | `DV48T3_bf.02-1` |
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