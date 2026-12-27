# closure.py

````python
#!/usr/bin/env python3
"""Compute the transitive import closure of Lean modules inside a source root.
usage: closure.py <lean_root> <module> [<module> ...]
Prints local modules (one per line, topologically unsorted) to stdout and
external imports to stderr."""
import sys, os, re
root = sys.argv[1]
todo = list(sys.argv[2:])
seen = {}
external = set()
imp_re = re.compile(r'^\s*(?:public\s+)?(?:meta\s+)?import\s+(?:all\s+)?([A-Za-z0-9_.«»\']+)')
def strip_comments(src):
    # remove block comments (nested) and line comments
    out = []; i = 0; depth = 0; n = len(src)
    while i < n:
        if src.startswith('/-', i):
            depth += 1; i += 2; continue
        if depth and src.startswith('-/', i):
            depth -= 1; i += 2; continue
        if depth:
            i += 1; continue
        if src.startswith('--', i):
            j = src.find('\n', i)
            i = n if j < 0 else j
            continue
        out.append(src[i]); i += 1
    return ''.join(out)
while todo:
    m = todo.pop()
    if m in seen: continue
    p = os.path.join(root, m.replace('.', '/') + '.lean')
    if not os.path.isfile(p):
        external.add(m); continue
    with open(p, encoding='utf-8') as f:
        src = f.read()
    body = strip_comments(src)
    imps = []
    for line in body.split('\n'):
        mm = imp_re.match(line)
        if mm:
            imps.append(mm.group(1))
        elif line.strip() and not line.strip().startswith('module') and not line.strip().startswith('prelude'):
            break
    seen[m] = imps
    todo.extend(imps)
for m in sorted(seen): print(m)
for e in sorted(external): print(e, file=sys.stderr)
````
