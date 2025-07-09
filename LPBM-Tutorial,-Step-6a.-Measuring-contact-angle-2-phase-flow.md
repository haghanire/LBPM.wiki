In this step of the LBPM tutorial we provide a methodology to mesure contact angle based on simulation of two-fluid flow using a color lattice Boltzmann model. An overview of the the workflow is available from [Erfani et al.](https://link.springer.com/article/10.1007/s11242-023-02044-x) and color model implemented within LBPM is available from [McClure et al.](https://link.springer.com/article/10.1007/s10596-020-10028-9). Simulations of 2-phase flow are performed using `lbpm_color_simulator`.

The `input.db` is similar to the previous Tutorial with including a `Color` section for the multiphase parameters. The initial condition (distribution of the fluids) is taken from the CT images, and the workflow tries to find the best `ComponentAffinity` which resutls in the minimum changes in the fluid morphology from the initial CT images. A single `ComponentAffinity` is considered for a ganglion, however, the workflow can be extended to consider several ones based on the capacity of the optimization algorithm. 

The `input.db` file looks like

```code
Domain {
   Filename = "subdomain_confined.raw"  
   ReadType = "8bit"        // data type
   nproc = 1, 1, 1          // process grid
   n = 30, 26, 26           // sub-domain size
   N = 30, 26, 26           // size of original_image
   voxel_length = 3.58      // voxel length (in microns)
   ReadValues = 0, 1, 2     // labels within the original image
   WriteValues = 0, 1, 2    // associated labels to be used by LBPM
   offset = 0, 0, 0         // offset from the origin for the simulation region
   InletLayers = 0, 0, 0    // specify 10 layers along the z-inlet
   checkerSize = 0          // size of the checker to use
   BC = 4                   // boundary condition type (0 for periodic, 1 for P, 2 for velocity, 3 for dynamic P, 4 for flux)
}
Color {
    tauA = 0.7;             // relaxation time for fluid A (labeled as "1")       
    tauB = 0.7;             // relaxation time for fluid B (labeled as "2") 
    rhoA   = 1.0;           // density for fluid A (in lattice units)
    rhoB   = 1.0;           // density for fluid B (in lattice units)
    alpha = 1e-3;           // controls the surface tension
    beta  = 0.95;           // controls the interface width 
    F = 0, 0, 0             // controls the external force
    Restart = false         // initialize simulation from restart file?
    timestepMax = 10000     // maximum number of timesteps to perform before exit
    ComponentLabels = 0     // number of immobile component labels in the input image
    ComponentAffinity = 0.9 // wetting condition for each immobile component
    flux = 0.0              // volumetric flux at the z-inlet in voxels per timestep
}
Analysis {
    analysis_interval = 250         // Frequency to perform analysis
    visualization_interval = 1000   // Frequency to write visualization data
    restart_interval = 10000        // Frequency to write restart data
    restart_file = "Restart"        // Filename to use for restart file (will append rank)
    N_threads    = 1                // Number of threads to use for analysis
    load_balance = "independent"    // Load balance method to use: "none", "default", independent"
}
Visualization {
    write_silo = false          // write SILO databases with assigned variables
    save_8bit_raw = true        // write labeled 8-bit binary files with phase assignments
    save_phase_field = false    // save phase field within SILO database
    save_pressure = false       // save pressure field within SILO database
    save_velocity = false       // save velocity field within SILO database
}
FlowAdaptor {

}
```
Here, `N` and `n` are adjusted for each ganglion, and during the optimization process, the value of `ComponentAffinity` is updated based on the result from the **Nelder-Mead** optimization algorithm.

Since the system is assumed to be stationary (no flow), most fluid properties — except the surface tension coefficient `alpha` (which affects convergence rate) — are not critical. Thus, density and viscosity ratios are set to unity, regardless of experimental data. The default value `timestepMax = 10000` should be sufficient for a zero-velocity domain. However, an initial check for the smallest and largest ganglia is recommended.

As the input image includes only one immobile (solid) label, we set `ComponentLabels = 0`, assuming label `0` represents the solid phase. Based on this, all voxels labeled `0` will be assigned the wetting value defined by `ComponentAffinity`.

### Optimization Loop

- Starts with `ComponentAffinity = 0` (corresponding to a contact angle of 90°)
- Optimizes within its bounds:
  - `1.0` → fluid A is the wetting fluid
  - `-1.0` → fluid B is the wetting fluid

After determining the optimal `ComponentAffinity` for a ganglion, the workflow proceeds to the next one until all ganglia have been processed. The following figure shows the complete workflow.

![Workflow](https://github.com/user-attachments/assets/57e81275-4855-47e0-850c-4b2dab4afb47)


An important parameter in the `Analysis` section is `visualization_interval`. The final visualization output (`save_8bit_raw = true`) is used to evaluate how close the final fluid morphology is to the initial CT image. Hence, choosing the correct output file is crucial for accurate **error analysis**.


The workflow is implemented in **Python** and is available in the GitHub repository: [`Wettability_multiphase`](https://github.com/haghanire/Wettability_multiphase)

[Proceed to next step in tutorial](https://github.com/OPM/LBPM/wiki/LBPM-Tutorial,-Step-7.--Morphological--Initial-Conditions-for-2-phase-Flow)
