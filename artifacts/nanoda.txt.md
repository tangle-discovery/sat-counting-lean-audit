# nanoda.txt

````
nanoda (github.com/ammkrn/nanoda_lib, commit 7aa17cf6d5aca6a298db935f5a317076db2d1e25, cargo build --release), an independent Lean 4 type checker written in Rust.
Input: the export of the theorem's dependency cone produced by lean4export with the same targets the comparator uses.

===== export =====
project: ./published/lean
module: OAI.Algorithms.SubexponentialSAT.Main
export file: ./export/nanoda.ndjson
start_utc=2026-12-15T06:01:38Z
lean4export_exit_code=0 export_seconds=117 export_bytes=2355643683 export_lines=43633756
{"meta":{"exporter":{"name":"lean4export","version":"3.1.0"},"format":{"version":"3.1.0"},"lean":{"githash":"5045d0056413266e57c625dcd7c365b10e377c52","version":"4.34.1"}}}

===== attempt 1: 4 threads, default stack -> killed by the container for lack of memory (exit 137) =====
{"export_file_path": "./export/nanoda.ndjson", "use_stdin": false, "num_threads": 4,
 "permitted_axioms": ["propext", "Quot.sound", "Classical.choice"],
 "unpermitted_axiom_hard_error": true, "nat_extension": true, "string_extension": true,
 "print_success_message": true}
nanoda_exit_code=137 nanoda_seconds=161 nanoda=nanoda_lib 7aa17cf6d5aca6a298db935f5a317076db2d1e25 threads=4

===== attempt 2: 1 thread, default 32 MB stack -> stack overflow in the checker (exit 134) =====
{"export_file_path": "./export/nanoda.ndjson", "use_stdin": false, "num_threads": 1,
 "permitted_axioms": ["propext", "Quot.sound", "Classical.choice"],
 "unpermitted_axiom_hard_error": true, "nat_extension": true, "string_extension": true,
 "print_success_message": true}

thread 'thread_0' (96835) has overflowed its stack
fatal runtime error: stack overflow, aborting
nanoda_exit_code=134 nanoda_seconds=368 threads=1

===== attempt 3: 1 thread, stack limit 8 GiB -> success =====
{
 "export_file_path": "./export/nanoda.ndjson",
 "use_stdin": false,
 "num_threads": 1,
 "permitted_axioms": [
  "propext",
  "Quot.sound",
  "Classical.choice"
 ],
 "unpermitted_axiom_hard_error": true,
 "nat_extension": true,
 "string_extension": true,
 "print_success_message": true,
 "stack_size_bytes": 8589934592
}
Checked 95180 declarations with no typechecker errors, 1 pretty printer errors: [
    "Unable to print axioms",
]
nanoda_exit_code=0 nanoda_seconds=644 threads=1 stack_size_bytes=8589934592

The line about the pretty printer concerns nanoda's optional printing of declarations, which was not configured; the same line appears on a trivial correct input (see ruler-tests).

===== the export contains the theorem itself, as a theorem with a proof term =====
$ grep -n -m1 '"str":"exact_count_and_sat"' nanoda.ndjson
43631082:{"in":980789,"str":{"pre":32708,"str":"exact_count_and_sat"}}      (name 980789 resolves to OAI.Algorithms.SubexponentialSAT.SqrtLogSpace.exact_count_and_sat)
$ tail -n 2700 nanoda.ndjson | grep '"name":980789'
{"thm":{"all":[980789],"levelParams":[],"name":980789,"type":42554816,"value":42557374}}
````
