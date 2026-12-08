Development manual:
`docs/development-manual.md`, relative to this file, is the source of truth for
how I write code: naming, code order, comments, JSDoc, folders, CSS, Cogent
components, and SQL. Follow it.

It is long, so read it by part rather than whole. The parts are General,
JavaScript and Node, CSS and HTML (CHESS), Cogent, SQL, and Dictionary. Each
`####` heading states one rule, so a part's headings are its checklist. Before
writing or reviewing code, list the headings of General and of every part the
code touches, then read the full text of any rule that applies. For example:

    awk '/^```/{f=!f} !f && /^# /{p=($0 ~ /^# (General|JavaScript and Node)$/)} p && !f && /^#{1,4} /' docs/development-manual.md

Component work also needs the Cogent part. The Dictionary is for looking up a
term, not for reading through.

Tmp:
Every script you write for your own use — probes, type checks, benchmarks,
verification harnesses, one-offs — goes under /tmp. This applies even to a
throwaway you plan to delete: write it to /tmp in the first place. Only files I
asked you to produce belong in the working tree.
