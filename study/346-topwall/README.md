# #346 and the top-wall error on a strongly stretched x1 grid

## Question

On a stretched x1 grid with 1.5x jumps in cell width, #346 (41ee4fd4, "x1 density reference without the interior
binomial; face density from the x1 linear rows") makes the perturbation error in the three cells next to the top
reflecting wall about 1.6 to 1.8 times larger. The same change makes the error next to the bottom wall and in the
interior smaller. We would like to know which part of #346 causes the top-wall increase, and whether it is expected
from the change or a defect at the top wall.

## Case

The case is the overturning-mode problem of `tests/test_wb_ref4_order.py`, run to t = 2 on a stretched x1 grid.

- Background: the neutral polytrope of that test (gamma 5/3, m = 1.5, g = 2.5, R = 1, T_top = 1, 3 pressure e-folds),
  so Lz = expm1(1.2) = 2.3201169227365472 and Lx = 2 Lz, periodic in x2.
- Perturbation: the momentum seed of that test, rho0 v1 = A k sin(qz) cos(kx), rho0 v2 = -A q cos(qz) sin(kx), with
  A = 1e-3. Initial cell averages come from that test's `cell_average_prims(zf, xf, lz, amp)` with the stretched zf.
- A second run with A = 0 (the rest state) on the same grid is subtracted, so the error measures the perturbation only.
- Decks: `stress_n40.yaml` (40 x 80) and `stress_n80.yaml` (80 x 160) in this directory. They are identical for the
  A = 1e-3 and A = 0 runs, and the x1 faces are listed in them (`geometry/x1f`). Reflecting x1 walls, weno5 with
  scale on, lmars, rk3, cfl 0.4, `implicit-scheme: 1`, constant gravity grav1 = -2.5, FP64 on CPU.

## Error measure

1. Take the x1 velocity of each run at t = 2 and form d = v1(A = 1e-3) - v1(A = 0).
2. Compute the same difference on a fine uniform reference grid and average it conservatively onto the stretched
   cells (in x1 by cell-volume overlap, in x2 by block averaging), giving d_ref.
3. The error is |d - d_ref| / max|d_ref|, maximised over x2 for each x1 cell.
4. Report the maximum over the three cells next to each wall and over the cells in the middle 80% of the height.

## What we measured (snapy, same decks)

| Grid | Band | v2.13.7 (2a7bffe9, before #346) | v2.13.8 (41ee4fd4, #346) | v3.1.0 (617d939a) |
|---|---:|---:|---:|---:|
| 40 x 80 | top | 5.598e-3 | 8.816e-3 | 8.816e-3 |
| 40 x 80 | bottom | 3.135e-4 | 2.465e-4 | 2.465e-4 |
| 40 x 80 | interior | 4.555e-3 | 3.020e-3 | 3.020e-3 |
| 80 x 160 | top | 7.411e-4 | 1.309e-3 | 1.309e-3 |
| 80 x 160 | bottom | 4.967e-5 | 4.864e-5 | 4.864e-5 |
| 80 x 160 | interior | 9.752e-4 | 7.265e-4 | 7.265e-4 |

v2.13.8 and v3.1.0 agree to 5e-12, so the later wall changes (#359, #362) do not move these numbers. Each run took
201 steps with no retries.

## What to check

1. Reproduce the v2.13.7 and v2.13.8 top-wall numbers with your own uniform reference (state its resolution and
   show it is converged at these error levels).
2. Find which part of #346 moves the top-wall band: the removed interior binomial in the cell reference, or the face
   density taken from the x1 linear rows. Show it with a run that changes only that part.
3. Say whether the increase is what the change should do near a reflecting wall where the cell widths jump, or a
   defect. If it is a defect, name the code lines and the smallest fix, with a test that fails before the fix.
