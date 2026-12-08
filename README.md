# MEMS second-order parameter conversion skill

Download [mems-second-order-v1.0.0.zip](mems-second-order-v1.0.0.zip). The tested package is from commit `f4d28d5`.

Extract the archive, open the `mems-second-order` folder in MATLAB R2024b, and run `run_tests.m`. The package includes `SKILL.md` with inputs, units, examples, model limits and verification instructions.

The converter checks a linear single-mode mechanical model and computes parameters and static displacement sensitivity. The included test record reports 12/12 checks in MATLAB R2024b Update 10; tests cover basic, changed and boundary inputs. See `tests/VERIFICATION.md` in the archive for evidence and sources.
