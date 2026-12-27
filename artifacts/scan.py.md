# scan.py

````python
#!/usr/bin/env python3
"""Static token scan of Lean sources, with comments removed.
usage: scan.py <root> <modules.txt>
Reports, per pattern, the number of matching files and each hit (file:line: text)."""
import sys, os, re, json
root, modfile = sys.argv[1], sys.argv[2]
mods = [l.strip() for l in open(modfile) if l.strip()]
def strip(src):
    out = []; i = 0; depth = 0; n = len(src)
    while i < n:
        if depth:
            if src.startswith('/-', i): depth += 1; i += 2; continue
            if src.startswith('-/', i): depth -= 1; i += 2; continue
            if src[i] == '\n': out.append('\n')
            i += 1; continue
        if src.startswith('/-', i): depth = 1; i += 2; continue
        if src.startswith('--', i):
            j = src.find('\n', i); i = n if j < 0 else j; continue
        c = src[i]
        out.append(c); i += 1
    return ''.join(out)
pats = {
 'sorry': r'(?<![A-Za-z0-9_.\'])sorry(?![A-Za-z0-9_\'])',
 'sorryAx': r'sorryAx',
 'admit': r'(?<![A-Za-z0-9_.\'])admit(?![A-Za-z0-9_\'])',
 'axiom_decl': r'(?m)^[ \t]*(?:@\[[^\]]*\][ \t]*)*(?:private[ \t]+|protected[ \t]+|noncomputable[ \t]+|unsafe[ \t]+|partial[ \t]+)*axiom\b',
 'axiom_word': r'(?<![A-Za-z0-9_.\'])axiom(?![A-Za-z0-9_\'])',
 'native_decide': r'native_decide',
 'ofReduceBool': r'ofReduceBool|reduceBool|reduceNat|trustCompiler',
 'decide_native': r'decide\s*\+native|decide\s*\(\s*native',
 'bv_decide': r'bv_decide',
 'implemented_by': r'implemented_by',
 'extern': r'(?<![A-Za-z0-9_.\'])extern(?![A-Za-z0-9_\'])',
 'unsafe': r'(?<![A-Za-z0-9_.\'])unsafe(?![A-Za-z0-9_\'])',
 'partial': r'(?m)^[ \t]*(?:private[ \t]+|protected[ \t]+)*partial[ \t]+def\b',
 'opaque': r'(?<![A-Za-z0-9_.\'])opaque(?![A-Za-z0-9_\'])',
 'csimp': r'csimp',
 'macro/elab/syntax decl': r'(?m)^[ \t]*(?:scoped[ \t]+|local[ \t]+)?(?:macro|macro_rules|elab|elab_rules|syntax|declare_syntax_cat)\b',
 'notation/infix decl': r'(?m)^[ \t]*(?:scoped[ \t]+|local[ \t]+)?(?:notation|infix[lr]?|prefix|postfix)\b',
 'run_cmd/run_meta/#eval': r'(?m)^[ \t]*(?:run_cmd|run_meta|run_elab|#eval|#exit|initialize|builtin_initialize)\b',
 'simproc/dsimproc decl': r'(?m)^[ \t]*(?:scoped[ \t]+|local[ \t]+)?(?:simproc|dsimproc|simproc_decl|dsimproc_decl|declare_simp_like_tactic|register_simp_attr)\b',
 'attribute commands': r'(?m)^[ \t]*(?:local[ \t]+|scoped[ \t]+)?attribute\b',
 'set_option': r'(?m)set_option\s+([A-Za-z0-9_.]+)',
 'debug/kernel options': r'debug\.skipKernelTC|kernel\.|Elab\.async|bootstrap\.|trustLevel',
 'addDecl/Environment': r'addDecl|Environment\.add|addAndCompile|ofExcept|evalExpr|evalConst|Lean\.Elab\.Command|Lean\.Meta\b|open Lean\b|import Lean\b',
 'unseal/irreducible/reducible': r'(?m)^[ \t]*(?:unseal|seal)\b',
 '#exit': r'#exit',
 'include_str/import all': r'include_str|import all',
 'instance of Decidable by Classical': r'Classical\.dec|open Classical|open scoped Classical',
}
res = {k: [] for k in pats}
setopts = {}
for m in mods:
    p = os.path.join(root, m.replace('.', '/') + '.lean')
    s = strip(open(p, encoding='utf-8').read())
    lines = s.split('\n')
    for k, pat in pats.items():
        for mm in re.finditer(pat, s):
            ln = s.count('\n', 0, mm.start()) + 1
            res[k].append((m, ln, lines[ln-1].strip()[:160]))
            if k == 'set_option':
                setopts[mm.group(1)] = setopts.get(mm.group(1), 0) + 1
for k in pats:
    hits = res[k]
    files = sorted({h[0] for h in hits})
    print(f'## {k}: {len(hits)} hits in {len(files)} files')
    if k == 'set_option':
        for o, c in sorted(setopts.items(), key=lambda x: -x[1]): print(f'   {o}: {c}')
        continue
    for h in hits[:40]:
        print(f'   {h[0]}:{h[1]}: {h[2]}')
    if len(hits) > 40: print(f'   ... {len(hits)-40} more')
````
