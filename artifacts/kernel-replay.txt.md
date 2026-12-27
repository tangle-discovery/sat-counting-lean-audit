# kernel-replay.txt

````
modules read: 2569
constants to replay: 89081 (plus 953 repeated on-demand theorems, same statement as one already collected, checked separately)
  ctor: 739
  def: 25216
  inductive: 533
  opaque: 6
  rec: 533
  theorem: 62054
trusted base imports (52): #[Init, Lean.Elab.Tactic.Omega, Mathlib, Mathlib.Algebra.BigOperators.Fin, Mathlib.Algebra.BigOperators.Group.Finset.Powerset, Mathlib.Algebra.BigOperators.GroupWithZero.Finset, Mathlib.Algebra.BigOperators.Intervals, Mathlib.Algebra.MvPolynomial.Degrees, Mathlib.Algebra.MvPolynomial.Eval, Mathlib.Algebra.Order.BigOperators.Group.Finset, Mathlib.Algebra.Order.BigOperators.Group.List, Mathlib.Algebra.Order.BigOperators.Ring.Finset, Mathlib.Algebra.Polynomial.Eval.Coeff, Mathlib.Algebra.Ring.GeomSum, Mathlib.Algebra.Ring.InjSurj, Mathlib.Analysis.SpecialFunctions.Log.Base, Mathlib.Data.Fin.Basic, Mathlib.Data.Fin.Tuple.Basic, Mathlib.Data.Finset.Lattice.Fold, Mathlib.Data.Finset.Powerset, Mathlib.Data.Fintype.BigOperators, Mathlib.Data.Fintype.Card, Mathlib.Data.Fintype.EquivFin, Mathlib.Data.Fintype.Powerset, Mathlib.Data.Fintype.Prod, Mathlib.Data.Fintype.Sigma, Mathlib.Data.Fintype.Vector, Mathlib.Data.List.Defs, Mathlib.Data.List.Forall2, Mathlib.Data.List.Induction, Mathlib.Data.List.MinMax, Mathlib.Data.List.Nodup, Mathlib.Data.List.OfFn, Mathlib.Data.List.Range, Mathlib.Data.List.SplitLengths, Mathlib.Data.Nat.Choose.Bounds, Mathlib.Data.Nat.Digits.Lemmas, Mathlib.Data.Nat.Find, Mathlib.Data.Nat.Log, Mathlib.Data.Nat.Size, Mathlib.Data.Nat.Sqrt, Mathlib.Data.Prod.Lex, Mathlib.Data.Rat.Cast.Order, Mathlib.Data.Vector.Basic, Mathlib.Logic.Equiv.Fin.Basic, Mathlib.SetTheory.Cardinal.Finite, Mathlib.Tactic.FinCases, Mathlib.Tactic.GCongr, Mathlib.Tactic.Linarith, Mathlib.Tactic.NormNum, Mathlib.Tactic.NormNum.NatLog, Mathlib.Tactic.Ring]
kernel replay finished in 1929 s
constants not replayed because they are unsafe or partial (never usable in a proof): 747
  of these, compiler auxiliaries named `<function>._unsafe_rec`: 747; others:
constants absent from the replayed environment without that explanation: 0
repeated on-demand theorems whose alternative proof the kernel also accepted: 953
root OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_and_sat is present in the replayed kernel environment as a theorem
axioms reachable from the root in the replayed kernel environment: #[Classical.choice, Quot.sound, propext]
REPLAY-OK: the Lean kernel accepted every constant of the listed modules

real	32m52.433s
user	24m16.880s
sys	1m33.809s
````
