# StatementCompare.lean

````lean
/-
Kernel-term comparison of a statement between two compiled modules.

  lean --run StatementCompare.lean <solutionModule> <challengeModule> <constant>

Both modules are loaded into separate environments.  Starting from <constant>
in the challenge environment, the tool walks every constant the *statement*
depends on: the type of the root, and for every other constant its type and
its value (definitions), constructors and recursor rules (inductives).
 * A constant defined outside the challenge module (Lean core, Mathlib, ...)
   must exist in the solution environment under the same name and come from
   the same module.  Both environments load that module from the same .olean
   file, so the declaration is the same object.
 * A constant defined in the challenge module must have a counterpart of the
   same name in the solution environment, of the same kind, with the same
   universe parameters and structurally equal type and value.  Private names
   are compared after removing the module-specific private prefix.
The root is compared by type only: its value is `sorry` in the challenge and
the real proof in the solution.
-/
import Lean
open Lean

def normName (n : Name) : Name := (privateToUserName? n).getD n

def normExpr (e : Expr) : Expr :=
  e.replace fun
    | .const n ls => some (.const (normName n) ls)
    | _ => none

def moduleOf (env : Environment) (n : Name) : Name :=
  match env.getModuleIdxFor? n with
  | some idx => env.header.moduleNames[idx.toNat]!
  | none => `«<main>»

def kindOf : ConstantInfo → String
  | .axiomInfo _ => "axiom" | .defnInfo _ => "def" | .thmInfo _ => "theorem"
  | .opaqueInfo _ => "opaque" | .quotInfo _ => "quot" | .ctorInfo _ => "ctor"
  | .recInfo _ => "rec" | .inductInfo _ => "inductive"

structure St where
  seen : NameSet := {}
  local_ : Array Name := #[]
  lib : Array Name := #[]

partial def walk (envC : Environment) (chal : Name) (isRoot : Bool) (n : Name) : StateM St Unit := do
  if (← get).seen.contains n then return
  modify fun s => { s with seen := s.seen.insert n }
  let some ci := envC.find? n | return
  if moduleOf envC n != chal then
    modify fun s => { s with lib := s.lib.push n }
    return
  modify fun s => { s with local_ := s.local_.push n }
  let deps (e : Expr) : StateM St Unit := e.getUsedConstants.forM (walk envC chal false)
  deps ci.type
  match ci with
  | .defnInfo v => deps v.value
  | .thmInfo v => unless isRoot do deps v.value
  | .opaqueInfo v => deps v.value
  | .inductInfo v => v.ctors.forM (walk envC chal false); (walk envC chal false) (mkRecName n)
  | .recInfo v => v.rules.forM fun r => deps r.rhs
  | _ => pure ()

unsafe def main (args : List String) : IO UInt32 := do
  let [solStr, chalStr, constStr] := args | do
    IO.eprintln "usage: StatementCompare <solutionModule> <challengeModule> <constant>"; return 2
  initSearchPath (← findSysroot)
  let sol := solStr.toName; let chal := chalStr.toName; let root := constStr.toName
  let envS ← importModules #[{ module := sol }] {} (trustLevel := 0)
  let envC ← importModules #[{ module := chal }] {} (trustLevel := 0)
  let some _ := envC.find? root | do IO.eprintln s!"root missing in challenge: {root}"; return 2
  let some _ := envS.find? root | do IO.eprintln s!"root missing in solution: {root}"; return 2
  -- index of private names in the solution environment, by user-facing name
  let privS : Std.HashMap Name Name := envS.constants.fold (init := {}) fun m n _ =>
    match privateToUserName? n with
    | some u => m.insert u n
    | none => m
  let findS (n : Name) : Option ConstantInfo :=
    match envS.find? n with
    | some ci => some ci
    | none => (privS.get? (normName n)).bind envS.find?
  let (_, st) := (walk envC chal true root).run {}
  IO.println s!"solution module:  {sol}"
  IO.println s!"challenge module: {chal}"
  IO.println s!"root: {root}"
  IO.println s!"statement closure: {st.local_.size} constants defined in the challenge module, {st.lib.size} library constants referenced directly"
  let mut bad := 0
  -- library constants: same name, same defining module
  let mut libBad := 0
  for n in st.lib do
    match envS.find? n with
    | none => libBad := libBad + 1; IO.println s!"LIBRARY MISSING in solution: {n}"
    | some _ =>
      if moduleOf envS n != moduleOf envC n then
        libBad := libBad + 1
        IO.println s!"LIBRARY MODULE DIFFERS: {n}: solution {moduleOf envS n}, challenge {moduleOf envC n}"
  IO.println s!"library constants with a different or missing origin: {libBad}"
  bad := bad + libBad
  let srt := st.local_.qsort (fun a b => a.toString < b.toString)
  for n in srt do
    let some c := envC.find? n | continue
    match findS n with
    | none => bad := bad + 1; IO.println s!"MISSING   {kindOf c} {n}"
    | some s =>
      let isRoot := n == root
      let mut ok := true
      let mut why := ""
      if kindOf c != kindOf s then ok := false; why := why ++ s!" kind {kindOf c} vs {kindOf s};"
      if c.levelParams != s.levelParams then ok := false; why := why ++ " universe params;"
      if normExpr c.type != normExpr s.type then ok := false; why := why ++ " type;"
      match c, s with
      | .defnInfo a, .defnInfo b =>
        if normExpr a.value != normExpr b.value then ok := false; why := why ++ " value;"
      | .thmInfo a, .thmInfo b =>
        unless isRoot do
          if normExpr a.value != normExpr b.value then ok := false; why := why ++ " proof;"
      | .opaqueInfo a, .opaqueInfo b =>
        if normExpr a.value != normExpr b.value then ok := false; why := why ++ " value;"
      | .inductInfo a, .inductInfo b =>
        if a.ctors.map normName != b.ctors.map normName || a.numParams != b.numParams
            || a.numIndices != b.numIndices || a.all.map normName != b.all.map normName
            || a.isRec != b.isRec || a.isUnsafe != b.isUnsafe then
          ok := false; why := why ++ " inductive data;"
      | .ctorInfo a, .ctorInfo b =>
        if a.cidx != b.cidx || a.numParams != b.numParams || a.numFields != b.numFields
            || normName a.induct != normName b.induct then
          ok := false; why := why ++ " constructor data;"
      | .recInfo a, .recInfo b =>
        if a.numParams != b.numParams || a.numIndices != b.numIndices || a.numMotives != b.numMotives
            || a.numMinors != b.numMinors || a.k != b.k
            || a.rules.map (fun r => (normName r.ctor, r.nfields, normExpr r.rhs))
               != b.rules.map (fun r => (normName r.ctor, r.nfields, normExpr r.rhs)) then
          ok := false; why := why ++ " recursor data;"
      | _, _ => pure ()
      let smod := moduleOf envS s.name
      if ok then
        IO.println s!"SAME      {kindOf c} {normName n}  [solution module {smod}]{if isRoot then "  (root: type compared, proof not compared)" else ""}"
      else
        bad := bad + 1
        IO.println s!"DIFFERENT {kindOf c} {normName n}  [solution module {smod}]:{why}"
  IO.println s!"mismatches: {bad}"
  IO.println s!"STATEMENT-IDENTICAL: {decide (bad = 0)}"
  return (if bad = 0 then 0 else 1)
````
