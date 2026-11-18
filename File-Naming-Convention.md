# Method
## Photogrammetry
Photogrammetry creates three-dimensional models from overlapping photographs. The software reconstructs geometry by identifying common visual features between images (Lee, 2024, 23). 

## 3D Gaussian Splatting (3DGS)
3D Gaussian Splatting is a volumetric rendering technique capable of generating highly detailed three-dimensional scenes (Kerbl et al., 2023, 2). Rather than producing conventional polygon meshes, 3DGS represents objects using millions of semi-transparent ellipsoids known as splats (Cao, Cui and Schwertfeger, 2025, 31522). However the method does not in itself render useful meshes for modelling and fabrication purposes, there have been recent developments that introduces algorithms trained on edge and surface detection. These have been able to construct meshes from a Gaussian Splats. 

## Featureless object scans (FOS)
Featureless object scans is a scanning method developed and distributed by KIRI Innovation for the KIRI Engine using Neural Surface Reconstruction (NSR) (KIRI Team, 2025b). This technology is based on Neural Radiance Fields (NeRFs) that utilizes a neural network or algorithm to generate 3D representation based on 2D images via a 5D input. This input is sourced from 3D spatial location which are the x, y, z axis, and the viewing direction θ and φ. With this information the algorithm output volume density and spatial location. NeRFs are used to produce highly detailed 3D representation of objects as it’s able to process complex lighting scenarios such as reflections. It does, however, not produce workable meshes. NSR has been developed for the KIRI Engine to solve this problem, by employing Multilayer Perceptron (the Neural Network) the algorithm anticipates the objects appearance and reconstruct a surface mesh (KIRI Team, 2025a). 

## 3DGSFOS
3DGSFOS is the denomination used on the models processed using Kiri's updated 3DGS model as of  27/10/2026 where FOS is now rolled in. 

# Capture
## Circumambulated
Experimenter moved around the object with the camera.

## Turntable
The object was placed on a turntable and the camera mounted to a platform.

# Conditions
### Backlit 1 Lamp
### Backlit 2 Lamps
### High Reflection 1
### High Reflection 2
### Office
### Overhead
### Painted Edge
### Soft light
### Tent
### UV Dark
### UV Dome
### UV+Vis1
### UV+Vis2
