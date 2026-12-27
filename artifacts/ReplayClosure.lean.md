# ReplayClosure.lean

````lean
/-
Kernel replay of a set of compiled modules in one pass.

  lean --run ReplayClosure.lean <modules.txt> [<root constant>]

<modules.txt> lists module names, one per line (the audited closure).  The tool
 1. reads the .olean of every listed module and collects all constants they declare;
 2. builds an environment from the *other* imports of those modules only
    (here: Mathlib and Lean core, loaded from their .olean files and trusted);
 3. replays every collected constant through the Lean kernel with
    `Lean.Kernel.Environment.replay`, in dependency order.
No listed module is taken on trust: a declaration that reached an .olean
without passing the kernel (environment manipulation, `debug.skipKernelTC`)
is rejected here.  This is the check `leanchecker` performs per module, done
once for the whole closure.  If a root constant is given, its axioms are then
collected by walking the replayed kernel environment.
-/
import Lean
import Lean.Replay
open Lean

partial def axiomsOf (env : Kernel.Environment) (root : Name) : NameSet := Id.run do
  let mut seen : NameSet := {}
  let mut axs : NameSet := {}
  let mut stack : Array Name := #[root]
  while !stack.isEmpty do
    let n := stack.back!
    stack := stack.pop
    if seen.contains n then continue
    seen := seen.insert n
    let push (st : Array Name) (e : Expr) : Array Name :=
      e.getUsedConstants.foldl (fun acc c => acc.push c) st
    match env.find? n with
    | some (.axiomInfo v)  => axs := axs.insert n; stack := push stack v.type
    | some (.defnInfo v)   => stack := push (push stack v.type) v.value
    | some (.thmInfo v)    => stack := push (push stack v.type) v.value
    | some (.opaqueInfo v) => stack := push (push stack v.type) v.value
    | some (.quotInfo _)   => pure ()
    | some (.ctorInfo v)   => stack := push stack v.type
    | some (.recInfo v)    => stack := push stack v.type
    | some (.inductInfo v) => stack := v.ctors.foldl (fun acc c => acc.push c) (push stack v.type)
    | none => pure ()
  return axs

unsafe def main (args : List String) : IO UInt32 := do
  let (modFile, root?) ← match args with
    | [f] => pure (f, none)
    | [f, r] => pure (f, some r.toName)
    | _ => do IO.eprintln "usage: ReplayClosure <modules.txt> [<root constant>]"; return 2
  initSearchPath (← findSysroot)
  let mods := (← IO.FS.lines modFile).filterMap fun l =>
    let l := l.trimAscii.toString
    if l.isEmpty then none else some l.toName
  let modSet : NameSet := mods.foldl (fun s m => s.insert m) {}
  let mut newConstants : Std.HashMap Name ConstantInfo := {}
  let mut baseImports : Array Import := #[]
  let mut baseSeen : NameSet := {}
  let mut kinds : Std.HashMap String Nat := {}
  let mut alternates : Array TheoremVal := #[]
  for m in mods do
    let (data, _region) ← readModuleData (← findOLean m)
    if data.isModule then
      throw <| IO.userError s!"{m} uses the module system; this tool reads only the main .olean part"
    for imp in data.imports do
      unless modSet.contains imp.module || baseSeen.contains imp.module do
        baseSeen := baseSeen.insert imp.module
        baseImports := baseImports.push imp
    for name in data.constNames, ci in data.constants do
      -- Lean generates some auxiliary theorems on demand (for example equation lemmas
      -- `f.eq_1`), so two modules that do not import each other may both contain one.
      -- Lean's importer accepts a repeated name only for theorems with the same type and
      -- universe parameters (`subsumesInfo` in Lean/Environment.lean); the proofs may differ.
      -- The same rule is applied here, and every repeated proof is kept and checked by the
      -- kernel after the main replay, under a fresh name.
      if let some prev := newConstants.get? name then
        match prev, ci with
        | .thmInfo a, .thmInfo b =>
          unless a.type == b.type && a.levelParams == b.levelParams do
            throw <| IO.userError s!"theorem declared twice with different statements: {name}"
          alternates := alternates.push b
          continue
        | _, _ => throw <| IO.userError s!"non-theorem constant declared twice: {name}"
      newConstants := newConstants.insert name ci
      let k := match ci with
        | .axiomInfo _ => "axiom" | .defnInfo _ => "def" | .thmInfo _ => "theorem"
        | .opaqueInfo _ => "opaque" | .quotInfo _ => "quot" | .ctorInfo _ => "ctor"
        | .recInfo _ => "rec" | .inductInfo _ => "inductive"
      kinds := kinds.insert k (kinds.getD k 0 + 1)
  IO.println s!"modules read: {mods.size}"
  IO.println s!"constants to replay: {newConstants.size} (plus {alternates.size} repeated on-demand theorems, same statement as one already collected, checked separately)"
  for (k, c) in kinds.toArray.qsort (fun a b => a.1 < b.1) do
    IO.println s!"  {k}: {c}"
  IO.println s!"trusted base imports ({baseImports.size}): {(baseImports.map (·.module)).qsort (fun a b => a.toString < b.toString)}"
  let (_, s) ← importModulesCore baseImports |>.run
  let env ← finalizeImport s baseImports {} 0 false false (isModule := true)
  let base := env.toKernelEnv
  for (n, _) in newConstants do
    if (base.find? n).isSome then
      throw <| IO.userError s!"constant already present in the trusted base: {n}"
  let t0 ← IO.monoMsNow
  let kenv ← base.replay newConstants
  let t1 ← IO.monoMsNow
  -- `replay` skips unsafe and partial constants by design (the kernel does not accept them as
  -- logical declarations, and no safe declaration can refer to them).  They are listed.
  let mut missing := 0
  let mut skipped : Array Name := #[]
  let mut unexplained : Array Name := #[]
  for (n, ci) in newConstants do
    if (kenv.find? n).isNone then
      missing := missing + 1
      if ci.isUnsafe || ci.isPartial then skipped := skipped.push n else unexplained := unexplained.push n
  let byName (a : Array Name) := a.qsort (fun x y => x.toString < y.toString)
  IO.println s!"kernel replay finished in {(t1 - t0) / 1000} s"
  IO.println s!"constants not replayed because they are unsafe or partial (never usable in a proof): {skipped.size}"
  let isUnsafeRec (n : Name) : Bool := match n with | .str _ s => s == "_unsafe_rec" | _ => false
  IO.println s!"  of these, compiler auxiliaries named `<function>._unsafe_rec`: {(skipped.filter isUnsafeRec).size}; others:"
  for n in byName (skipped.filter (fun n => !isUnsafeRec n)) do IO.println s!"  {n}"
  IO.println s!"constants absent from the replayed environment without that explanation: {unexplained.size}"
  for n in (byName unexplained).extract 0 100 do IO.println s!"  {n}"
  missing := unexplained.size
  -- repeated on-demand theorems: check each alternative proof against the same statement
  let mut altIdx := 0
  for v in alternates do
    altIdx := altIdx + 1
    let fresh := (`_audit_alternate).appendIndexAfter altIdx ++ v.name
    match kenv.addDeclCore 0 0 (.thmDecl { v with name := fresh, all := [fresh] }) (cancelTk? := none) with
    | .ok _ => pure ()
    | .error _ => throw <| IO.userError s!"kernel rejected a repeated proof of {v.name}"
  IO.println s!"repeated on-demand theorems whose alternative proof the kernel also accepted: {alternates.size}"
  if let some root := root? then
    match kenv.find? root with
    | none => IO.println s!"ROOT MISSING after replay: {root}"; return 1
    | some ci =>
      let kind := match ci with | .thmInfo _ => "theorem" | .defnInfo _ => "def" | _ => "other"
      IO.println s!"root {root} is present in the replayed kernel environment as a {kind}"
      let axs := (axiomsOf kenv root).toArray.qsort (fun a b => a.toString < b.toString)
      IO.println s!"axioms reachable from the root in the replayed kernel environment: {axs}"
  IO.println (if missing == 0 then "REPLAY-OK: the Lean kernel accepted every constant of the listed modules" else "REPLAY-INCOMPLETE")
  return (if missing == 0 then 0 else 1)
````
