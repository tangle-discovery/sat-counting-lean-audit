# comparator.txt

````
project: ./published/lean
config: ComparatorChallenges/SubexponentialSAT.json
{
  "challenge_module": "ComparatorChallenges.SubexponentialSAT",
  "solution_module": "OAI.Algorithms.SubexponentialSAT.Main",
  "theorem_names": [
    "OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_and_sat"
  ],
  "definition_names": [],
  "permitted_axioms": [
    "propext",
    "Quot.sound",
    "Classical.choice"
  ],
  "enable_nanoda": false
}
comparator: leanprover/comparator tag v4.34.0 (d03acab154d269c06e60e4de7e4cc85deebff94b), built with leanprover/lean4:v4.34.1
lean4export: 076e8e57707e813375e8f9da8bf989799ace9680, built with leanprover/lean4:v4.34.1
landrun: landrun version 0.2.0
git: /usr/bin/git (git version 2.55.1)
start_utc=2026-12-15T05:40:33Z
warning: PrimeNumberTheoremAnd: repository './published/lean/.lake/packages/PrimeNumberTheoremAnd' has local changes
warning: HexBareiss: repository './published/lean/.lake/packages/HexBareiss' has local changes
warning: lemmata: repository './published/lean/.lake/packages/lemmata' has local changes
warning: cslib: repository './published/lean/.lake/packages/cslib' has local changes
warning: complexitylib: repository './published/lean/.lake/packages/complexitylib' has local changes
warning: belyi: repository './published/lean/.lake/packages/belyi' has local changes
warning: formal-schemes: repository './published/lean/.lake/packages/formal-schemes' has local changes
warning: elliptic-curves: repository './published/lean/.lake/packages/elliptic-curves' has local changes
warning: tempered-fundamental-groups: repository './published/lean/.lake/packages/tempered-fundamental-groups' has local changes
warning: oka: repository './published/lean/.lake/packages/oka' has local changes
warning: orbicurve-cores: repository './published/lean/.lake/packages/orbicurve-cores' has local changes
warning: pi1: repository './published/lean/.lake/packages/pi1' has local changes
warning: heights: repository './published/lean/.lake/packages/heights' has local changes
warning: genl: repository './published/lean/.lake/packages/genl' has local changes
warning: tate-curves-theta: repository './published/lean/.lake/packages/tate-curves-theta' has local changes
warning: iut: repository './published/lean/.lake/packages/iut' has local changes
warning: gromov: repository './published/lean/.lake/packages/gromov' has local changes
warning: SphereEversion: repository './published/lean/.lake/packages/SphereEversion' has local changes
warning: schoenflies-lean: repository './published/lean/.lake/packages/schoenflies-lean' has local changes
warning: ClassFieldTheory: repository './published/lean/.lake/packages/ClassFieldTheory' has local changes
warning: AINTLIB: repository './published/lean/.lake/packages/AINTLIB' has local changes
warning: AbsorptionCutoff: repository './published/lean/.lake/packages/AbsorptionCutoff' has local changes
warning: StrongPNT: repository './published/lean/.lake/packages/StrongPNT' has local changes
warning: carleson: repository './published/lean/.lake/packages/carleson' has local changes
warning: rellich-kondrachov: repository './published/lean/.lake/packages/rellich-kondrachov' has local changes
warning: Zeta3Irrational: repository './published/lean/.lake/packages/Zeta3Irrational' has local changes
warning: fixed-point-theorems: repository './published/lean/.lake/packages/fixed-point-theorems' has local changes
Building ComparatorChallenges.SubexponentialSAT
[landrun:warn] 2026/12/15 05:40:38 kernel supports Landlock ABI v4, so these default restrictions are not enforced: device ioctl (ABI v5), pathname UNIX socket connections (ABI v9), UDP bind/connect/send (ABI v10), abstract UNIX socket and signal scoping (ABI v6)
warning: PrimeNumberTheoremAnd: repository './published/lean/.lake/packages/PrimeNumberTheoremAnd' has local changes
warning: HexBareiss: repository './published/lean/.lake/packages/HexBareiss' has local changes
warning: lemmata: repository './published/lean/.lake/packages/lemmata' has local changes
warning: cslib: repository './published/lean/.lake/packages/cslib' has local changes
warning: complexitylib: repository './published/lean/.lake/packages/complexitylib' has local changes
warning: belyi: repository './published/lean/.lake/packages/belyi' has local changes
warning: formal-schemes: repository './published/lean/.lake/packages/formal-schemes' has local changes
warning: elliptic-curves: repository './published/lean/.lake/packages/elliptic-curves' has local changes
warning: tempered-fundamental-groups: repository './published/lean/.lake/packages/tempered-fundamental-groups' has local changes
warning: oka: repository './published/lean/.lake/packages/oka' has local changes
warning: orbicurve-cores: repository './published/lean/.lake/packages/orbicurve-cores' has local changes
warning: pi1: repository './published/lean/.lake/packages/pi1' has local changes
warning: heights: repository './published/lean/.lake/packages/heights' has local changes
warning: genl: repository './published/lean/.lake/packages/genl' has local changes
warning: tate-curves-theta: repository './published/lean/.lake/packages/tate-curves-theta' has local changes
warning: iut: repository './published/lean/.lake/packages/iut' has local changes
warning: gromov: repository './published/lean/.lake/packages/gromov' has local changes
warning: SphereEversion: repository './published/lean/.lake/packages/SphereEversion' has local changes
warning: schoenflies-lean: repository './published/lean/.lake/packages/schoenflies-lean' has local changes
warning: ClassFieldTheory: repository './published/lean/.lake/packages/ClassFieldTheory' has local changes
warning: AINTLIB: repository './published/lean/.lake/packages/AINTLIB' has local changes
warning: AbsorptionCutoff: repository './published/lean/.lake/packages/AbsorptionCutoff' has local changes
warning: StrongPNT: repository './published/lean/.lake/packages/StrongPNT' has local changes
warning: carleson: repository './published/lean/.lake/packages/carleson' has local changes
warning: rellich-kondrachov: repository './published/lean/.lake/packages/rellich-kondrachov' has local changes
warning: Zeta3Irrational: repository './published/lean/.lake/packages/Zeta3Irrational' has local changes
warning: fixed-point-theorems: repository './published/lean/.lake/packages/fixed-point-theorems' has local changes
⚠ [8924/8924] Replayed ComparatorChallenges.SubexponentialSAT
warning: ComparatorChallenges/SubexponentialSAT.lean:194:8: declaration uses `sorry`
Build completed successfully (8924 jobs).
[landrun:warn] 2026/12/15 05:40:47 kernel supports Landlock ABI v4, so these default restrictions are not enforced: device ioctl (ABI v5), pathname UNIX socket connections (ABI v9), UDP bind/connect/send (ABI v10), abstract UNIX socket and signal scoping (ABI v6)
Exporting #[Quot, Quot.mk, Quot.lift, Quot.ind, OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_and_sat, propext, Quot.sound, Classical.choice, Nat.add, Nat.sub, Nat.mul, Nat.pow, Nat.gcd, Nat.div, Nat.mod, Nat.beq, Nat.ble, Nat.land, Nat.lor, Nat.xor, Nat.shiftLeft, Nat.shiftRight, String.ofList, Char.ofNat, List, eagerReduce, Nat, String, String.mk, Char, optParam, autoParam, semiOutParam, outParam] from ComparatorChallenges.SubexponentialSAT
Building OAI.Algorithms.SubexponentialSAT.Main
[landrun:warn] 2026/12/15 05:40:56 kernel supports Landlock ABI v4, so these default restrictions are not enforced: device ioctl (ABI v5), pathname UNIX socket connections (ABI v9), UDP bind/connect/send (ABI v10), abstract UNIX socket and signal scoping (ABI v6)
warning: PrimeNumberTheoremAnd: repository './published/lean/.lake/packages/PrimeNumberTheoremAnd' has local changes
warning: HexBareiss: repository './published/lean/.lake/packages/HexBareiss' has local changes
warning: lemmata: repository './published/lean/.lake/packages/lemmata' has local changes
warning: cslib: repository './published/lean/.lake/packages/cslib' has local changes
warning: complexitylib: repository './published/lean/.lake/packages/complexitylib' has local changes
warning: belyi: repository './published/lean/.lake/packages/belyi' has local changes
warning: formal-schemes: repository './published/lean/.lake/packages/formal-schemes' has local changes
warning: elliptic-curves: repository './published/lean/.lake/packages/elliptic-curves' has local changes
warning: tempered-fundamental-groups: repository './published/lean/.lake/packages/tempered-fundamental-groups' has local changes
warning: oka: repository './published/lean/.lake/packages/oka' has local changes
warning: orbicurve-cores: repository './published/lean/.lake/packages/orbicurve-cores' has local changes
warning: pi1: repository './published/lean/.lake/packages/pi1' has local changes
warning: heights: repository './published/lean/.lake/packages/heights' has local changes
warning: genl: repository './published/lean/.lake/packages/genl' has local changes
warning: tate-curves-theta: repository './published/lean/.lake/packages/tate-curves-theta' has local changes
warning: iut: repository './published/lean/.lake/packages/iut' has local changes
warning: gromov: repository './published/lean/.lake/packages/gromov' has local changes
warning: SphereEversion: repository './published/lean/.lake/packages/SphereEversion' has local changes
warning: schoenflies-lean: repository './published/lean/.lake/packages/schoenflies-lean' has local changes
warning: ClassFieldTheory: repository './published/lean/.lake/packages/ClassFieldTheory' has local changes
warning: AINTLIB: repository './published/lean/.lake/packages/AINTLIB' has local changes
warning: AbsorptionCutoff: repository './published/lean/.lake/packages/AbsorptionCutoff' has local changes
warning: StrongPNT: repository './published/lean/.lake/packages/StrongPNT' has local changes
warning: carleson: repository './published/lean/.lake/packages/carleson' has local changes
warning: rellich-kondrachov: repository './published/lean/.lake/packages/rellich-kondrachov' has local changes
warning: Zeta3Irrational: repository './published/lean/.lake/packages/Zeta3Irrational' has local changes
warning: fixed-point-theorems: repository './published/lean/.lake/packages/fixed-point-theorems' has local changes
ℹ [9425/10432] Replayed OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafStatisticsProgramAudit
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafStatisticsProgramAudit.lean:9:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafStatisticsProgram.program_primitive' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafStatisticsProgramAudit.lean:10:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafStatisticsProgram.Arity.program_primitive' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafStatisticsProgramAudit.lean:11:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafStatisticsProgram.Finalize.program_runsIn' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafStatisticsProgramAudit.lean:12:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafStatisticsProgram.Binary.lifted_eval' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
ℹ [9470/10432] Replayed OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafStatisticsProgramPositivity
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafStatisticsProgramPositivity.lean:59:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafStatisticsProgram.arity_pos_of_free_pos' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
ℹ [10117/10798] Replayed OAI.Algorithms.SubexponentialSAT.SqrtLog.SquarefreeKeyMapProgram
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/SquarefreeKeyMapProgram.lean:537:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.Squarefree.KeyMapProgram.native_map_trace' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/SquarefreeKeyMapProgram.lean:538:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.Squarefree.KeyMapProgram.mapped_eq_filter_map' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
ℹ [10628/10798] Replayed OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafQueryFrontendExact
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafQueryFrontendExact.lean:89:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafQueryFrontend.frontend_eval_with_inputLengths' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
ℹ [10655/10798] Replayed OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafQueryFrontendReplay
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafQueryFrontendReplay.lean:179:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafQueryFrontend.frontend_avoids_outerCarried' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafQueryFrontendReplay.lean:180:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafQueryFrontend.frontend_eval_rebase_outerCarried' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
ℹ [10656/10798] Replayed OAI.Algorithms.SubexponentialSAT.SqrtLog.PackingCallerProgramReplay
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/PackingCallerProgramReplay.lean:77:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.PackingCallerProgram.Replay.command_avoids' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/PackingCallerProgramReplay.lean:78:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.PackingCallerProgram.Replay.replay' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
ℹ [11161/11246] Replayed OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafParametersProgramSerializationBounds
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafParametersProgramSerializationBounds.lean:63:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafParametersProgram.Serialization.guarded_lengths_le' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLog/LeafParametersProgramSerializationBounds.lean:64:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafParametersProgram.Serialization.uniform_guarded_lengths_polynomial' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
ℹ [12013/12014] Replayed OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.Final
info: OAI/Algorithms/SubexponentialSAT/SqrtLogSpace/Final.lean:197:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.compiled_exact_count_and_sat' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLogSpace/Final.lean:198:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_and_sat' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLogSpace/Final.lean:199:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_eth' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLogSpace/Final.lean:200:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.sat_polynomial_space' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
info: OAI/Algorithms/SubexponentialSAT/SqrtLogSpace/Final.lean:201:0: 'OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.original_sat_main' depends on axioms: [propext,
 Classical.choice,
 Quot.sound]
Build completed successfully (12014 jobs).
[landrun:warn] 2026/12/15 05:41:06 kernel supports Landlock ABI v4, so these default restrictions are not enforced: device ioctl (ABI v5), pathname UNIX socket connections (ABI v9), UDP bind/connect/send (ABI v10), abstract UNIX socket and signal scoping (ABI v6)
Exporting #[Quot, Quot.mk, Quot.lift, Quot.ind, OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_and_sat, propext, Quot.sound, Classical.choice, Nat.add, Nat.sub, Nat.mul, Nat.pow, Nat.gcd, Nat.div, Nat.mod, Nat.beq, Nat.ble, Nat.land, Nat.lor, Nat.xor, Nat.shiftLeft, Nat.shiftRight, String.ofList, Char.ofNat, List, eagerReduce, Nat, String, String.mk, Char, optParam, autoParam, semiOutParam, outParam] from OAI.Algorithms.SubexponentialSAT.Main
Running Lean default kernel on solution.
Lean default kernel accepts the solution
Your solution is okay!
end_utc=2026-12-15T06:01:28Z
comparator_exit_code=0
wall_seconds=1255
peak_comparator_rss_GiB=13.19
peak_lean4export_rss_GiB=10.54
peak_cgroup_anon_GiB=14.92
oom_kill_count=1
````
