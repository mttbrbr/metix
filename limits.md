---
layout: default
title: Limits
permalink: /limits/
---

# Limits and open problems
<p class="subtitle">This page matters more than the others.</p>

## It does not finish on two real geometries

On a Formula Student **front wing** (391k wall triangles, many thin blades and parallel foils 2 to 3 mm apart) and on a **full car body** (414k wall triangles, roof bars, window trims, mirrors, bumpers), Metix does not produce a mesh. Both stop at the same point: about 1% of the triangles of the layer front are not Delaunay faces, and a single one is enough to stop the core.

Where they are: on details smaller than the layer stack. The layer columns get squashed there, and the front copies the defects of the wall. The front is **folded** in those places, so nothing built on top can repair it. This is not a calculation error, it is a property of the construction. Layer-first meshing has a structural weak point at small notches and thin blades, and it is the one we are attacking.

## Approaches we tried for this, and what happened

| Idea | Outcome |
|---|---|
| Close narrow gaps in the solid before meshing (morphological closing) | dropped for the front wing: the surface moves at most 0.06 mm, there is nothing to close. Still useful for contacts and slits |
| Fill the zone above the front with our own Voronoi cells | dropped: two prototypes agree the front is folded, so nothing above it can fix it |
| A second, coarse and smooth front above the first | promising, it is Delaunay; the joint between the two fronts is missing |
| Rebuild the whole volume with Voronoi cells | dropped: it loses the layers |
| Patch only the sick zones with the coarse front | dropped: the patch is perfect inside, the seam fails |
| Merge small sick triangles into a few big ones | in progress, two variants |

Smaller attempts that failed, with numbers, are in the technical manual: collapsing tiny Voronoi faces (cells invert), thinning columns to make the front Delaunay (it helps for a while, then stalls), splitting every feature edge (the wall grows by 15% and gets worse).

## Known weaknesses on cases that do run

* **Skewness**: Metix gives 3 to 8 on several cases, snappyHexMesh gives well under 1 on the sphere. A good part of the bad faces are tiny faces in the core or next to the front.
* **Very thin layers on sharp edges**: with a first layer of 2.5e-5 on a wing, 883 faces are over 70 degrees non-orthogonal (a `checkMesh` warning, not an error). snappyHexMesh avoids this by removing layers there. Our cure would be fewer layers inside the fans, not yet done.
* **Sharp noses smaller than the layer stack**: the cells next to the nose of a flap are the worst in the multi-body case.
* **Tiny Voronoi faces** near the front, from nearly co-spherical point sets.
* **Run-to-run variation**: numbers on the hard cases move between code versions and thresholds. A threshold that fixes one case worsens another (the 0.1% vertex welding fixed the spheres and made the wing slightly worse: skewness 3.46 to 3.59).
* **Wall remeshing**: with default settings the tip edge of a wing can turn by 33 degrees in a single edge at the nose; the sizing should follow curve curvature and does not yet.
* **2D**: about 12 cells with aspect ratio over 1000 on a NACA section at y+ 1.

## Process limits

* Part of the Python code is still slow (the remesher takes 40 to 60 s for 7 to 14k triangles); moving it to Rust is ongoing.
* The testing is automatic on small cases. The hard geometries are run by hand.
* One developer.
