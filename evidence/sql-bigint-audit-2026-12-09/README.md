# SQL integer divisions — recovered audit results

Related upstream contribution: https://github.com/dask/dask/pull/12742

Archived on 2026-12-09. This is a saved result of a synthetic comparison of the PR's integer interpolation formula against floating-point interpolation and SQLite partition predicates, not a run of Dask's integration suite or upstream CI.

- Seed: 12742; NumPy 2.3.5; SQLite 3.46.1.
- 2,656 simulated scenarios and 261,778 input rows checked.
- Patched formula: 2,656/2,656 exact division and SQL partition checks.
- Original formula: 212/2,656 exact division and SQL partition checks; 2,392 cases with a wrong SQL row multiset.

The original audit generator was not recovered, so these are historical reported outputs, not a fresh independently reproduced run. The two archived copies matched byte-for-byte (SHA-256 of the recovered source: 53259aa7d517404366fd0adfdc0024e196357040684dee81f2d1200b97e819ce). No production data was used. This branch is evidence only and does not modify the upstream PR branch or Dask implementation.
