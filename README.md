# From Lempel–Ziv parsing to local time in equilibrium Gaussian dynamics

This package contains synthetic outputs and source code only. The manuscript uses natural logarithms. Work from the unpacked root. With the Python packages in requirements.txt installed, run

    python3 verify.py
    python3 figures.py

Compare the first command with checks.txt. The second writes six vector PDFs to figures/. Fonts, metadata and rounding can vary. No C++ build or new simulations are needed for these steps. The verifier enumerates nonempty ternary strings up to length 11, evaluates the crossing coefficients with 48 decimal working precision and compares the paired variances. It does not certify 48 digits or prove the limit theorems.

## Map

- Figure 1 uses analytical functions. Figures 2 and 3 use means.csv, example.log and slopes.csv. raw.csv holds the corresponding continuous-model trials and auxiliary oscillator trials. The supplementary discrete illustration uses its own paired generator.
- Figure 4 uses inertia.csv, stats.csv and rank.csv. records.csv contains nested prefixes. Negative horizons denote point counts. Archive comparisons use independent scales.
- Figure 5 uses joined.csv, counts.csv and the analytic duration integral. Groups 3 and 4 in counts.csv are the two endpoint oscillators. The driver and position sign counts are proxies, not exact local time or exact continuous crossings.
- Figure 6 and Table 3 use report.csv, joined.csv, decomposition.csv, bootstrap.csv and correction.csv. Groups 0, 1 and 2 denote inertia ratios 0.01, 0.001 and 0.0001. Each replicate contributes both durations and both grids. Path A is the parent and B the refinement. Table 1 summarizes limits and Table 2 uses the quadratures in verify.py.
- Plot colors are defined in figures.py. Only the root plotting script generates the manuscript panels.

## Optional simulation replay

These historical generators are computationally expensive and may require adaptation to a non-macOS C++17 environment. The original setup used macOS arm64, Python 3.14 and pydivsufsort 0.0.23. Use an isolated directory for each run. Standard-library Gaussian draws can differ between platforms. The package omits intermediate binary traces. The root data are frozen and are not overwritten by these commands. Run commands inside the indicated sources subdirectory.

1. discrete — c++ -std=c++17 -O3 -ffp-contract=off -shared -fPIC native.cpp -o native.so, then python3 example.py. The input length is fixed at 3000.
2. For Langevin_review, Nested_Langevin and Cluster_review install the suffix library in each with python3 -m pip install --no-deps --target deps pydivsufsort==0.0.23 and run bash build.sh. For Langevin_review create parts/, execute bash start.sh for each argument 1 to 4 and run python3 analyse.py. For Nested_Langevin create rows/ and raw/, run run.py, check.py and analyse.py with Python. For Cluster_review create rows/, times/ and raw/, then run replay.py and analyse.py. The reference rows are supplied.
3. Chaos_dual — compare.py uses paired.csv and fine.csv in the absence of trace/. For a full replay install the suffix library to ../libs instead of deps and provide the macOS symlink libdivsufsort.3.dylib to libdivsufsort.3.0.1.dylib if needed. Run bash build.sh, python3 bridge.py, c++ -std=c++17 -ffp-contract=off -O3 -fPIC -shared sparse.cpp -o sparse.so, python3 checks.py, then refine.py with one BLAS thread, followed by compare.py. Do not run run.py separately. In replication/correction, calc.py uses the supplied parent inputs to evaluate finite corrections.
