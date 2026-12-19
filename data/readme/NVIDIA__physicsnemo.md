NVIDIA PhysicsNeMo 

   Build, train, and scale physics AI models with PyTorch. 

   Documentation  ·
   Examples  ·
   Models  ·
   Blog  ·
   Discussions  ·
   Contributing 

NVIDIA PhysicsNeMo is an open-source PyTorch framework for physics machine learning
(physics ML), scientific machine learning (SciML), and AI for science and engineering.
It provides reusable library components and end-to-end training recipes.

```bash
pip install "nvidia-physicsnemo[cu13]"
```

For CUDA 12, a basic install, optional features, or source setup, refer to
[installation options](#installation-options).

## PhysicsNeMo in Action

     Aerodynamics 
     Weather Forecasting 

       Unified external aerodynamics  : train and compare current surface and volume models 
       StormCast  : generative regional weather forecasting 

     Semiconductor packaging 
     Structural mechanics 

       Underfill dispensing  : transient epoxy-interface prediction with GeoTransolver 
       Crash dynamics  : transient surrogates on deforming meshes 

     Geophysics 
     Healthcare 

       Diffusion FWI  : guided generative full-waveform inversion 
       Cardiovascular flow  : reduced-order prediction with MeshGraphNet 

     Data-center thermal design 
     Additive manufacturing 

       Data-center airflow  : real-time temperature and airflow prediction with a 3D U-Net surrogate 
       Metal sintering  : graph-based deformation prediction 

Every visual above comes from a PhysicsNeMo recipe or workflow.

## Why PhysicsNeMo

- **PyTorch-native and composable.** Use a complete architecture, a layer, a numerical
  operator, or a data transform without replacing your existing PyTorch workflow.
- **Built for scientific representations.** Work with regular grids, meshes, point
  clouds, graphs, and nested physical fields while preserving their structure.
- **Scale the sample itself.** Use `ShardTensor` domain parallelism to split a single
  high-resolution sample across GPUs, alongside PyTorch DistributedDataParallel (DDP) or
  Fully Sharded Data Parallel 2 (FSDP2).

## Explore Recipes

Start from a recipe and adapt it to your data, geometry, physics, and deployment
constraints. Explore by physical domain:

- ✈️ **Engineering design and CFD:** train and compare current surface and volume
  models with the
  [unified external-aerodynamics recipe](https://github.com/NVIDIA/physicsnemo/tree/main/examples/cfd/external_aerodynamics/unified_external_aero_recipe)
  or accelerate [data-center airflow](https://github.com/NVIDIA/physicsnemo/tree/main/examples/cfd/datacenter).
- 🌦️ **Weather, climate, and water:** build global forecasts from the
  [weather recipes](https://github.com/NVIDIA/physicsnemo/tree/main/examples/weather)
  or predict [floods](https://github.com/NVIDIA/physicsnemo/tree/main/examples/weather/flood_modeling).
- 🏗️ **Structures and manufacturing:** emulate
  [deforming structures](https://github.com/NVIDIA/physicsnemo/tree/main/examples/structural_mechanics/defor
