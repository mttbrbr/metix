---
layout: default
title: Features
permalink: /features/
---

# Features
<p class="subtitle">Each item is marked <b>works</b> (used in the validation cases), <b>experimental</b> (in the code, off by default, not reliable) or <b>missing</b>.</p>

## The pipeline

| Step | What it does | Status |
|---|---|---|
| Wall remeshing | Remeshes the input surface to a target size, with sizing that follows curvature and feature edges | works on the validation cases; fails on very dirty CAD |
| Feature edges | Detects sharp edges and creases from the geometry | works |
| Boundary layers | Extrudes layers from the wall; at convex creases the columns are fanned out into copies | works on the validation cases |
| Layer thinning | Layers are made thinner where two bodies are close or a nose is smaller than the layer stack | works, with known side effects (see Limits) |
| Delaunay core | Fills the volume between the last layer and the far field with a graded tetrahedral mesh, relaxed with Lloyd iterations | works |
| Front shield | Protects the interface between layers and core (on by default since 2026-11-20) | works |
| Voronoi dual | Writes the dual of the whole mesh as polyhedral cells in `constant/polyMesh` | works |
| Quality metrics and checks | Native metrics, an exit code that says whether the mesh is acceptable | works |
| 2D sections | A NACA code or a coordinate file, meshed one cell thick | works |
| OBJ and STL input | STL (ASCII or binary) and Wavefront OBJ, one patch per body or per solid | works |
| Boolean union of overlapping parts | Merges overlapping bodies before meshing | experimental |
| Anisotropic wall remeshing in the native kernel | Much faster than the Python version, off by default | experimental |
| snappyHexMesh fallback | If Metix fails on a case with snappy dictionaries, it can fall back to snappy, and only accepts the result if `checkMesh` passes | works (it is a safety net, not Metix itself) |
| Graphical interface, solver coupling, cloud service | not planned yet | missing |

<figure>
<img src="{{ '/assets/images/dual-cell.svg' | relative_url }}" alt="Dual polygon of a wall vertex and the layer cell it produces">
<figcaption>The dual idea in one picture: the dual polygon of a wall vertex, repeated layer after layer, makes a polyhedral layer cell. Schematic.</figcaption>
</figure>

## How it is used

One command, `metixMesh`, reads a dictionary in the OpenFOAM style plus the surfaces in `constant/triSurface`, and writes the mesh and a JSON report. There is a dry-run mode and a mode that runs `checkMesh` and returns an exit code.

## How it is built

* Python for the orchestration, a native kernel in Rust for the heavy parts (exact Delaunay, Lloyd, dual construction, welding, wall editing). Without the kernel everything falls back to Python, only slower.
* Multi-threaded.
* 18 automated test files, run on every change, plus two fast regression cases.
* A technical manual and a user manual, partly generated from the program itself.

## What it is not

* It is not a hex-dominant mesher. The output is polyhedral, with Voronoi-shaped cells.
* It is not yet a replacement for snappyHexMesh on arbitrary CAD. See [Limits]({{ '/limits/' | relative_url }}).
