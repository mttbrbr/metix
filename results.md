---
layout: default
title: Results
permalink: /results/
---

# Results
<p class="subtitle">One machine (AMD Ryzen 9 7900X3D, 12 cores, 24 threads), OpenFOAM v2412 and checkMesh 2512, one run per case unless stated. Repeat runs of the same case differ by about 0.4 s in time, but the quality numbers on hard cases move more than that between code versions.</p>

## Sphere, about 1M cells, 10 layers

Same STL, same box, same layer stack (first layer 3 mm, growth 1.2). Each mesher got one tuning pass on its sizing to land near 1M cells. Metix uses all threads, snappyHexMesh 12 MPI ranks.

| | Metix | snappyHexMesh |
|---|---|---|
| Mesh time | **22.3 s** (it was 52.8 s on 2026-11-19) | 22.6 s + 5.4 s reconstruct |
| Cells | 911,389 | 1,027,845 |
| Max non-orthogonality | **25.0** | 44.3 |
| Max skewness | 3.32 | **0.53** |
| Concave cells | 0 to 1 depending on the setting | 21,461 |
| Layers | 10 of 10 | 10 of 10, 100% thickness |

Read it honestly: Metix is a little faster on this case and has better orthogonality, but its **skewness is six times worse** than snappy's. The "concave cells" line favours Metix, but it is the kind of check that fires by nature on very thin layers. On one thread Metix takes 71.7 s.

## Larger meshes, with and without the front shield

| Case | Cells | Max non-ortho, before / after shield | Time |
|---|---|---|---|
| sphere | 0.9M | 46.6 / 25.0 | 22 s |
| larger sphere | 3.6M | 77.5 / 23.3 | 85 s |
| larger sphere | 4.3M | 44.0 / 23.8 | 118 s |
| larger sphere | 8.3M | 94.3 / 23.7 | 304 s |

For comparison, snappyHexMesh on a 5.3M-cell case: max non-orthogonality 49, **78,087 concave cells**, 163 s. Metix gets "Mesh OK" on the standard `checkMesh` for these; with the extended geometry checks 2 concave cells remain per mesh. These are all spheres. A sphere is the easy case.

## Where speed came from

On 2026-11-20 the sphere case went from 52.8 s to 22.3 s on 24 threads with **an identical mesh**. Four changes, measured one at a time: Lloyd per point (-7.3 s), polyMesh writer in Rust (-8.6 s), faster topology handling (-5.7 s), parallel Delaunay (-8.9 s). On one thread the gain is much smaller (81.1 s to 71.7 s): most of the win is parallelism.

## Validation

| Case | Cells | Outcome |
|---|---|---|
| Sphere, 3 layers | 7k | Mesh OK |
| NACA 0012, 2D, 8 layers | 4.7k | Mesh OK |
| NACA 0012, 2D graded, 12 layers | 12.9k | Mesh OK |
| Ellipsoid from STL, 15 layers | 44k | Mesh OK |
| Wing at y+ about 1 (20 layers) | 322k | no inverted faces, 1 skewed face; aspect ratio up to 1467, as expected for such layers |
| Sharp biconvex lens | 53.5k | Mesh OK on the standard checks |
| Cube with 8 corners | 57.1k | 1 skewed face (sliver at a corner) |
| Two spheres very close | 10.4k | Mesh OK, layers reduced to 14% in the gap |
| Wing in a large box with wake | 255k | 14 to 17 skewed faces, none inverted |
| Wing with flap, side plates and pod | 1.04M | no inverted faces, **max non-orthogonality 60.8, skewness 7.6, 1447 concave cells, 3 failed checks**, 204 s. Exit code 0, standard `checkMesh` says Mesh OK |

This multi-body case is the one that is **not clean**. The numbers also move between runs: with a different sampling threshold the same code gave 70.8 degrees and 7 bad faces.

## A real flow calculation

A mesh can pass `checkMesh` and still give a wrong answer, so we run a case: laminar flow around a sphere at Re = 100 with simpleFoam. The drag coefficient moves toward the reference value (1.09, from the Clift, Grace and Weber correlation) as the mesh is refined, ending 1 to 2% above it. The side walls of the box (0.8% blockage) explain that, not a proof that the mesh is perfect. This is a single case. We have no solver validation on a wing yet.

## What we have not measured

* No comparison of solver accuracy or convergence between Metix and snappyHexMesh meshes on the same case, except the sphere above.
* No memory comparison, except that the large wing case no longer exceeds 3 GB (peak 1.5 GB).
* No test on a second machine.
* No third-party user has run it.
