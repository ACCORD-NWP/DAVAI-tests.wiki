Tests versions and reference experiments
----------------------------------------

To be used in `davai-prep_xp -v <davai_tests_version> [-r <ref_xpid>] ...`

---

! BEWARE ! `DAVAI-env` version to be used:
* for `DV48T1_op0.04` & `dev_DV48T1_op1`  : `1.0.8` (== `master`)

  => `cd ~/repositories/DAVAI-env; git checkout 1.0.8`

* for `dev` and `dev_DV48T3` and later : `develop`

  => `cd ~/repositories/DAVAI-env; git checkout develop`

---

| _What to test_ | Basis of the dev | Nominal tests version | Reference XPID |
|:-----------------|:-----------------|:----------------------|:---------------|
| Merge branch CY49 | `CY48T3` | `DV48T3_to_49` | `dv-0148-belenos@mary` |
| Branch on top of `CY48T3_bf` | `CY48T3` | `DV48T3_bf` | `dv-0148-belenos@mary` |
| Branch on top of `CY48T1_op1.03` | `CY48T1_op1.03` | `DV48T1_op1.03` | `dv-0160-belenos@mary` |
| Dble branch `gco_CY48T1_op1` | `gco_CY48T1_op1` | `dev_DV48T1_op1` | `dv-0018-belenos@moureauxm` |
| _Development on top of_ `48T1_op0.04` | `CY48T1_op0.04` | `DV48T1_op0.04-2` | `dv-0018-belenos@moureauxm` |
