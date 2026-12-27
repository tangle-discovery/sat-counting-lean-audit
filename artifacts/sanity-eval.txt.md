# sanity-eval.txt

````
Concrete evaluation of the definitions used by the statement, on a three-variable formula.
Run in the build project: lake env lean -DautoImplicit=false Sanity.lean

===== Sanity.lean =====
import OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.Final
open OAI.Algorithms.SubexponentialSAT

/-! Concrete evaluations of the definitions the statement uses, on a tiny formula:
    F = (x0) ∧ (¬x0 ∨ x1) ∧ (x1 ∨ x2) over 3 variables.  -/
def lit (v : Fin 3) (p : Bool) : SAT.Literal (Fin 3) := ⟨v, p⟩
def F : SAT.CNF (Fin 3) :=
  { {lit 0 true}, {lit 0 false, lit 1 true}, {lit 1 true, lit 2 true} }

#eval Encoding.cnfNumbers F                      -- literal codes 2·v + polarity, sorted
#eval (Encoding.encodeCNF F).map (fun b => if b then 1 else 0)
#eval Encoding.formulaBitLength F
#eval SAT.count F                                -- x0 = 1, x1 = 1, x2 free: 2 assignments
#eval SqrtLogSpace.countWord (SAT.count F)       -- binary, least significant bit first
#eval decide (∀ C ∈ F, C.card ≤ 2)             -- unfolding of SAT.WidthAtMost 2 F
#eval decide (∀ C ∈ F, C.card ≤ 1)             -- unfolding of SAT.WidthAtMost 1 F
#eval SAT.count (insert (∅ : SAT.Clause (Fin 3)) F)   -- adding the empty clause: 0
#eval SAT.count (∅ : SAT.CNF (Fin 3))                 -- empty formula: 2^3
-- the smallest machine of the model: halts at once with a fixed answer
open Computation in
example : (PrimitiveMachine.constantMachine true).OutputsInTime [true, false] true 1 :=
  PrimitiveMachine.constantMachine_outputs true [true, false]

===== output (one line or block per #eval, in order) =====
[[0, 3], [1], [3, 5]]
[1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 1, 0, 1, 0, 0, 1, 1, 1, 1,
  1, 1, 1, 1, 1, 1, 0, 1, 0, 1, 0, ⋯]
105
2
[false, true]
true
false
0
8
````
