---
layout: default
title: Dev log
permalink: /devlog/
---

# Dev log
<p class="subtitle">72 commits in total, in the private repository. Most of the work happened in the last five weeks. The project started in June 2026 and was dormant for long stretches.</p>

| Date | What happened |
|---|---|
| 2026-06-21 | First commits: the idea and a first prototype |
| 2026-06 to 2026-10 | Sporadic work. A first working layer-first pipeline on simple shapes |
| 2026-10-26 to 10-30 | Intense week: about 60 commits. OBJ input, native kernel in Rust, sizing field, crease fans, boolean union, wall spacing, user and developer documentation. A CAD front wing breaks several assumptions |
| 2026-11-04 | The mesher is renamed to **Metix**. A fallback to snappyHexMesh, accepted only if `checkMesh` passes, is added. Decision: the method is built from published papers only, and a method that may be patented is set aside until it has been checked |
| 2026-11-20 | Parallel core, the front shield (max non-orthogonality on the large spheres drops from the range 44 to 94 to about 24), a sphere meshed in 22 s instead of 53 s, a technical manual, and comparison cases against snappyHexMesh |
| 2026-11-23 | Layer quality on wings, a blended wing body and a multi-body case with flap and pod. These now run to the end; the multi-body case is still not clean |
| 2026-11 | Experimental work on the two cases that still fail (front wing, car body): see [Limits]({{ '/limits/' | relative_url }}) |

## Next

* Close the front-wing and car-body cases. The coarse-front idea is the main candidate; the missing piece is the joint with the layers.
* Lower the skewness on the cases where it is above 3.
* Move the rest of the wall remesher from Python to the native kernel.
* Test on geometries that are not ours.

We do not give dates for these. Earlier estimates in the project notes have been wrong.
