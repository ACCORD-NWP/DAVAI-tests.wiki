Tests versions and reference experiments
----------------------------------------

Reminder: `davai-new_xp <IAL branch to be tested> -v <DAVAI-tests version>`

---

| _What to test_ | Basis of the dev | Nominal tests version |
|:-----------------|:-----------------|:----------------------|
| Merge branch CY49 | `CY48T3` | `DV48T3_to_49` |
| Branch on top of `CY48T3_bf` | `CY48T3` | `DV48T3_bf` |
| Branch on top of `CY48T1_op1.04` | `CY48T1_op1.04` | `DV48T1_op1.04` |
| _Dble branch_ `gco_CY48T1_op1` | `gco_CY48T1_op1` | `DV48T1_op1@DAVAI-env1.1.0` |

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