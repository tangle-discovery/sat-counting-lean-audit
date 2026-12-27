# ClosureAudit.lean

````lean
/-
Environment-level audit of the dependency closure of one constant.
Run (after the build) from the project directory:
  lake env lean --run ClosureAudit.lean <module> <constant>
Prints: the axioms the constant depends on (same traversal as `#print axioms`),
every constant of kind axiom / opaque / unsafe / partial in the closure, every
closure constant carrying `implemented_by` or `extern`, and constant counts per
top-level library and kind.
-/
import Lean
open Lean

structure VisitState where
  seen : NameSet := {}
  order : Array Name := #[]

partial def visit (env : Environment) (n : Name) : StateM VisitState Unit := do
  if (← get).seen.contains n then return
  modify fun s => { s with seen := s.seen.insert n, order := s.order.push n }
  let deps (e : Expr) : StateM VisitState Unit := e.getUsedConstants.forM (visit env)
  match env.find? n with
  | some (.axiomInfo v)  => deps v.type
  | some (.defnInfo v)   => deps v.type; deps v.value
  | some (.thmInfo v)    => deps v.type; deps v.value
  | some (.opaqueInfo v) => deps v.type; deps v.value
  | some (.quotInfo _)   => pure ()
  | some (.ctorInfo v)   => deps v.type
  | some (.recInfo v)    => deps v.type
  | some (.inductInfo v) => deps v.type; v.ctors.forM (visit env)
  | none => pure ()

instance : MonadEnv (StateM Environment) where
  getEnv := get
  modifyEnv f := modify f

def kindOf : ConstantInfo → String
  | .axiomInfo _ => "axiom" | .defnInfo _ => "def" | .thmInfo _ => "theorem"
  | .opaqueInfo _ => "opaque" | .quotInfo _ => "quot" | .ctorInfo _ => "ctor"
  | .recInfo _ => "rec" | .inductInfo _ => "inductive"

def moduleOf (env : Environment) (n : Name) : Name :=
  match env.getModuleIdxFor? n with
  | some idx => env.header.moduleNames[idx.toNat]!
  | none => `«<main>»

unsafe def main (args : List String) : IO UInt32 := do
  let [modStr, constStr] := args | do
    IO.eprintln "usage: ClosureAudit <module> <constant>"; return 2
  initSearchPath (← findSysroot)
  enableInitializersExecution
  let env ← importModules #[{ module := modStr.toName }] {} (trustLevel := 0) (loadExts := true)
  let root := constStr.toName
  let some rootInfo := env.find? root | do
    IO.eprintln s!"constant not found: {root}"; return 2
  IO.println s!"root: {root}"
  IO.println s!"root kind: {kindOf rootInfo}"
  IO.println s!"root module: {moduleOf env root}"
  let (_, acc) := (visit env root).run {}
  IO.println s!"closure size (constants reachable through types and values): {acc.order.size}"
  -- axioms, as #print axioms computes them
  let mut axioms : Array Name := #[]
  let mut opaques : Array Name := #[]
  let mut unsafes : Array Name := #[]
  let mut partials : Array Name := #[]
  let mut missing : Array Name := #[]
  let mut implBy : Array Name := #[]
  let mut externs : Array Name := #[]
  let mut kinds : Std.HashMap String Nat := {}
  let mut libs : Std.HashMap String Nat := {}
  let mut oaiModules : NameSet := {}
  for n in acc.order do
    match env.find? n with
    | none => missing := missing.push n
    | some ci =>
      let k := kindOf ci
      kinds := kinds.insert k (kinds.getD k 0 + 1)
      let m := moduleOf env n
      let lib := m.getRoot.toString
      libs := libs.insert lib (libs.getD lib 0 + 1)
      if m.getRoot == `OAI then oaiModules := oaiModules.insert m
      if ci.isUnsafe then unsafes := unsafes.push n
      if ci.isPartial then partials := partials.push n
      match ci with
      | .axiomInfo _ => axioms := axioms.push n
      | .opaqueInfo _ => opaques := opaques.push n
      | _ => pure ()
      if (Compiler.getImplementedBy? env n).isSome then implBy := implBy.push n
      if isExtern env n then externs := externs.push n
  let sorted (a : Array Name) := a.qsort (fun x y => x.toString < y.toString)
  IO.println s!"axioms in closure ({axioms.size}): {sorted axioms}"
  IO.println s!"constants missing from environment ({missing.size}): {sorted missing}"
  IO.println s!"unsafe constants in closure ({unsafes.size}): {sorted unsafes}"
  IO.println s!"partial constants in closure ({partials.size}): {sorted partials}"
  IO.println s!"opaque constants in closure ({opaques.size}); each is listed with whether the kernel holds a value for it:"
  for n in sorted opaques do
    let hasValue := match env.find? n with
      | some (.opaqueInfo v) => !v.value.isSorry && !(v.value.getUsedConstants.contains ``sorryAx)
      | _ => false
    IO.println s!"  {n}  [module {moduleOf env n}] value-present-and-sorry-free={hasValue}"
  -- `implemented_by` and `extern` only affect compiled code, never the kernel; they are
  -- listed in full for the audited library and counted for Lean core and Mathlib.
  let inOAI (n : Name) : Bool := (moduleOf env n).getRoot == `OAI
  IO.println s!"closure constants with @[implemented_by]: {implBy.size} in total, {(implBy.filter inOAI).size} defined in OAI modules"
  for n in sorted (implBy.filter inOAI) do
    IO.println s!"  {n}  [module {moduleOf env n}]"
  IO.println s!"closure constants with @[extern]: {externs.size} in total, {(externs.filter inOAI).size} defined in OAI modules"
  for n in sorted (externs.filter inOAI) do
    IO.println s!"  {n}  [module {moduleOf env n}]"
  IO.println "constants by kind:"
  for (k, c) in kinds.toArray.qsort (fun a b => a.1 < b.1) do
    IO.println s!"  {k}: {c}"
  IO.println "constants by library (root of defining module):"
  for (k, c) in libs.toArray.qsort (fun a b => a.1 < b.1) do
    IO.println s!"  {k}: {c}"
  IO.println s!"OAI modules contributing at least one closure constant: {oaiModules.size}"
  -- cross-check with the library implementation used by `#print axioms`
  let viaLean : Array Name := (collectAxioms root : StateM Environment (Array Name)).run' env
  IO.println s!"Lean.collectAxioms (the function behind `#print axioms`): {sorted viaLean}"
  return 0
````
