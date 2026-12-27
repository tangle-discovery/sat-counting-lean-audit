# axioms.txt

````
`#print axioms` messages printed while compiling Final.lean (lines 197-201), verbatim from the build log:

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

===== independent traversal of the compiled environment (ClosureAudit.lean) =====
root: OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_and_sat
root kind: theorem
root module: OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.Final
closure size (constants reachable through types and values): 94277
axioms in closure (3): #[Classical.choice, Quot.sound, propext]
constants missing from environment (0): #[]
unsafe constants in closure (0): #[]
partial constants in closure (0): #[]
opaque constants in closure (33); each is listed with whether the kernel holds a value for it:
  Asymptotics.wrapped._@.Mathlib.Analysis.Asymptotics.Defs.126441222._hygCtx._hyg.2  [module Mathlib.Analysis.Asymptotics.Defs] value-present-and-sorry-free=true
  Asymptotics.wrapped._@.Mathlib.Analysis.Asymptotics.Defs.1401907169._hygCtx._hyg.2  [module Mathlib.Analysis.Asymptotics.Defs] value-present-and-sorry-free=true
  Asymptotics.wrapped._@.Mathlib.Analysis.Asymptotics.Defs.2970832229._hygCtx._hyg.2  [module Mathlib.Analysis.Asymptotics.Defs] value-present-and-sorry-free=true
  Complex.wrapped._@.Mathlib.Analysis.Complex.Exponential.867311647._hygCtx._hyg.2  [module Mathlib.Analysis.Complex.Exponential] value-present-and-sorry-free=true
  Lean.opaqueId  [module Init.Core] value-present-and-sorry-free=true
  NormedSpace.wrapped._@.Mathlib.Analysis.Normed.Algebra.Exponential.267156490._hygCtx._hyg.8  [module Mathlib.Analysis.Normed.Algebra.Exponential] value-present-and-sorry-free=true
  Polynomial.wrapped._@.Mathlib.Algebra.Polynomial.Basic.2141038364._hygCtx._hyg.2  [module Mathlib.Algebra.Polynomial.Basic] value-present-and-sorry-free=true
  Polynomial.wrapped._@.Mathlib.Algebra.Polynomial.Eval.Defs.2849575019._hygCtx._hyg.2  [module Mathlib.Algebra.Polynomial.Eval.Defs] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.1259013419._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.1745762101._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.2153608522._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.2348678026._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.3158186288._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.326038627._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.3335671075._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.339334276._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.4282658333._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  Real.wrapped._@.Mathlib.Basic.Real.Basic.6358291._hygCtx._hyg.2  [module Mathlib.Basic.Real.Basic] value-present-and-sorry-free=true
  String.Internal.append  [module Init.Data.String.Bootstrap] value-present-and-sorry-free=true
  _private.OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafProgramQueryCleanup.0.OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafProgram.Query.cleanupPortsWrapped  [module OAI.Algorithms.SubexponentialSAT.SqrtLog.LeafProgramQueryCleanup] value-present-and-sorry-free=true
  _private.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.DisjointReuse.SparseDFSProgram.0.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.DisjointReuse.SparseDFSProgram.lowPortsWrapped  [module OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.DisjointReuse.SparseDFSProgram] value-present-and-sorry-free=true
  _private.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.HashMarkedReturn.0.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.HashMarkedReturn.upperPortsWrapped  [module OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.HashMarkedReturn] value-present-and-sorry-free=true
  _private.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.HeadSumAssembly.0.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.HeadSumAssembly.workPortsData  [module OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.HeadSumAssembly] value-present-and-sorry-free=true
  _private.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.NativeCode.0.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.NativeCode.lowerPortsWrapped  [module OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.NativeCode] value-present-and-sorry-free=true
  _private.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.NativeProgram.0.OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.Native.leafPortsWrapped  [module OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.NativeProgram] value-present-and-sorry-free=true
  wrapped._@.Mathlib.Algebra.BigOperators.Finprod.2417567597._hygCtx._hyg.8  [module Mathlib.Algebra.BigOperators.Finprod] value-present-and-sorry-free=true
  wrapped._@.Mathlib.Analysis.Calculus.FDeriv.Defs.1964793704._hygCtx._hyg.2  [module Mathlib.Analysis.Calculus.FDeriv.Defs] value-present-and-sorry-free=true
  wrapped._@.Mathlib.Analysis.Calculus.FDeriv.Defs.639413672._hygCtx._hyg.8  [module Mathlib.Analysis.Calculus.FDeriv.Defs] value-present-and-sorry-free=true
  wrapped._@.Mathlib.Analysis.Calculus.TangentCone.Defs.1253705803._hygCtx._hyg.2  [module Mathlib.Analysis.Calculus.TangentCone.Defs] value-present-and-sorry-free=true
  wrapped._@.Mathlib.LinearAlgebra.Dimension.Basic.3070247278._hygCtx._hyg.2  [module Mathlib.LinearAlgebra.Dimension.Basic] value-present-and-sorry-free=true
  wrapped._@.Mathlib.LinearAlgebra.Finsupp.LinearCombination.859253174._hygCtx._hyg.2  [module Mathlib.LinearAlgebra.Finsupp.LinearCombination] value-present-and-sorry-free=true
  wrapped._@.Mathlib.Topology.Algebra.InfiniteSum.Defs.1210274395._hygCtx._hyg.25  [module Mathlib.Topology.Algebra.InfiniteSum.Defs] value-present-and-sorry-free=true
  wrapped._@.Mathlib.Topology.Defs.Filter.2998874748._hygCtx._hyg.2  [module Mathlib.Topology.Defs.Filter] value-present-and-sorry-free=true
closure constants with @[implemented_by]: 6 in total, 0 defined in OAI modules
closure constants with @[extern]: 58 in total, 0 defined in OAI modules
constants by kind:
  axiom: 3
  ctor: 1454
  def: 23465
  inductive: 1234
  opaque: 33
  quot: 4
  rec: 337
  theorem: 67747
constants by library (root of defining module):
  Aesop: 1
  Batteries: 193
  Init: 7707
  Mathlib: 42058
  OAI: 44317
  Std: 1
OAI modules contributing at least one closure constant: 2068
Lean.collectAxioms (the function behind `#print axioms`): #[Classical.choice, Quot.sound, propext]

real	3m58.072s
user	2m35.757s
sys	0m16.455s
````
