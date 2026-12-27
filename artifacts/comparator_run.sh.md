# comparator_run.sh

````bash
#!/bin/bash
# The repository's own verification recipe (lean/ComparatorChallenges/README.md):
#   lake env comparator ComparatorChallenges/SubexponentialSAT.json
# usage: comparator_run.sh <project dir> <output prefix>
set -u
W=${AUDIT_ROOT:-"$PWD"}
PROJ=$1; OUT=$2
# /usr/bin first so that `git` is the system git: the Nix-store git of this container cannot
# be executed inside the Landlock sandbox (its loader lives outside the permitted paths).
export PATH=$HOME/.elan/bin:$W/comparator/gopath/bin:$W/comparator/lean4export-src/.lake/build/bin:/usr/bin:$PATH
cd "$PROJ"
echo -e "epoch\tcomparator_rss_kB\tlean4export_rss_kB\tcgroup_anon_bytes\toom_kill" > "$OUT.mem.tsv"
( while true; do
    c=$(ps -u "$(id -u)" -o rss=,comm= | awk '$2=="comparator" {s+=$1} END {print s+0}')
    e=$(ps -u "$(id -u)" -o rss=,comm= | awk '$2=="lean4export" {s+=$1} END {print s+0}')
    a=$(awk '$1=="anon" {print $2}' /sys/fs/cgroup/memory.stat)
    o=$(awk '$1=="oom_kill" {print $2}' /sys/fs/cgroup/memory.events)
    echo -e "$(date -u +%s)\t$c\t$e\t$a\t$o" >> "$OUT.mem.tsv"; sleep 10
  done ) &
S=$!
{
  echo "project: $PROJ"
  echo "config: ComparatorChallenges/SubexponentialSAT.json"; cat ComparatorChallenges/SubexponentialSAT.json
  echo "comparator: leanprover/comparator tag v4.34.0 (d03acab154d269c06e60e4de7e4cc85deebff94b), built with leanprover/lean4:v4.34.1"
  echo "lean4export: 076e8e57707e813375e8f9da8bf989799ace9680, built with leanprover/lean4:v4.34.1"
  echo "landrun: $(landrun --version 2>&1 | tail -1)"
  echo "git: $(which git) ($(git --version))"
  echo "start_utc=$(date -u +%FT%TZ)"
} > "$OUT.txt"
start=$(date +%s)
lake env $W/comparator/comparator-src/.lake/build/bin/comparator ComparatorChallenges/SubexponentialSAT.json >> "$OUT.txt" 2>&1
rc=$?
kill $S 2>/dev/null
{
  echo "end_utc=$(date -u +%FT%TZ)"
  echo "comparator_exit_code=$rc"
  echo "wall_seconds=$(( $(date +%s) - start ))"
  awk -F'\t' 'NR>1 {if($2>c)c=$2; if($3>e)e=$3; if($4>a)a=$4; o=$5} END {printf "peak_comparator_rss_GiB=%.2f\npeak_lean4export_rss_GiB=%.2f\npeak_cgroup_anon_GiB=%.2f\noom_kill_count=%s\n", c/1048576, e/1048576, a/1073741824, o}' "$OUT.mem.tsv"
} >> "$OUT.txt"
tail -12 "$OUT.txt"
````
