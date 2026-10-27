Tests versions and reference experiments
----------------------------------------

Reminder: `davai-new_xp <IAL branch to be tested> -v <DAVAI-tests version>`

---

**From CY50T1 onwards, switch to v2 of DAVAI, unified repository (DAVAI-env and DAVAI-tests) : all information to be found on https://github.com/ACCORD-NWP/DAVAI**

---

| _What to test_ | Basis of the dev | `DAVAI-tests` nominal tests version | `DAVAI-env` commandlines version |
|:---------------|:-----------------|:------------------------------------|:---------------------------------|
| Branch on top of `CY50` | `CY50` | `DV50` | `module load davai/1.1.11` |
| Branch on top of `CY49T2` | `CY49T2` | `DV49T2` | `module load davai/1.1.10` |
| Branch on top of `CY49T1_op1.09` | `CY49T1_op1.09` | `DV49T1_op1.09` | `module load davai/1.1.11` |
| Branch on top of `CY49T1_op1.10` | `CY49T1_op1.10` | `DV49T1_op1.10` | `module load davai/1.1.11` |
| Branch on top of `CY49T1_op1.11` | `CY49T1_op1.11` | `DV49T1_op1.11` | `module load davai/1.1.11` |
| Branch on top of `CY49T1` | `CY49T1` | `DV49T1` | `module load davai/1.1.10` |
||||
| Branch on top of `CY49T0_bf.02` | `CY49T0_bf.02` | `DV49T0_bf.02` | `module load davai/1.1.10` |
||||
| Branch on top of `CY48T3_bf.02` | `CY48T3_bf.02` | `DV48T3_bf.02-1` | `module load davai/1.1.10` |
| Branch on top of `CY48T1_op1.24` | `CY48T1_op1.24` | `DV48T1_op1.24` | `module load davai/1.1.10` |
| Branch on top of `CY48T1_op1.16` | `CY48T1_op1.16` | `DV48T1_op1.16` | `module load davai/1.1.10` |

The reference XP for each version is registered in the config file.

---

For `module` to find `davai`:
* on _belenos_:
  - `module use ~mary/public/modulefiles`
* on Atos/bologna:
  - `module use ~acrd/public/modulefiles`

cf. https://github.com/ACCORD-NWP/DAVAI-env#installation

