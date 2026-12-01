---
layout: default
title: Home
---

<div class="hero-section">
    <h1>Metix</h1>
    <p>A layer-first polyhedral mesher for OpenFOAM, in development.</p>
    <p>This site shows what it does today, what it does not, and how it is going. The numbers are ours, measured on one machine, and we say where they are weak.</p>
</div>

## What it is

Metix builds a mesh for an OpenFOAM case from a triangulated surface. It grows boundary layers from the wall, fills the rest of the domain with a graded Delaunay tetrahedral core, and writes the **Voronoi dual** of the whole thing as polyhedral cells. In an OpenFOAM case it is meant to replace `blockMesh`, `surfaceFeatureExtract` and `snappyHexMesh` with one command.

The name of the order matters: layers first, then the volume. snappyHexMesh does the opposite (volume first, layers squeezed in afterwards).

<figure>
<img src="{{ '/assets/images/pipeline.svg' | relative_url }}" alt="Metix pipeline in seven steps">
<figcaption>The pipeline, in the order it runs. Schematic drawn for this site.</figcaption>
</figure>

## Where it stands, in one paragraph

On simple and medium geometries (spheres, wings, a blended wing body, a wing with flap, plates and pod) Metix produces meshes that pass OpenFOAM `checkMesh`. On a sphere of about 0.9M cells it takes 22 s on 24 threads, against about 28 s for snappyHexMesh on 12 MPI ranks. On two **real, dirty** geometries, a Formula Student front wing and a full car body, **it still does not finish**. We are working on exactly that.

## Read next

* [Features]({{ '/features/' | relative_url }}): what the pipeline does, and how each feature is labelled (stable or experimental).
* [Results]({{ '/results/' | relative_url }}): the comparison with snappyHexMesh, case by case, with the cases where Metix loses.
* [Limits]({{ '/limits/' | relative_url }}): the open problems and the approaches we tried and dropped.
* [Dev log]({{ '/devlog/' | relative_url }}): what changed and when.
* [Transparency]({{ '/transparency/' | relative_url }}): what is public, what is not, and why.

<p class="subtitle">No source code is published on this site or in this repository.</p>
