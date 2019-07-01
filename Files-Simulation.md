Simulation is nothing less than just a collection of `Arepo` files within a particular simulation folder. The standard simulation folder has a following structure:

| File or directory    | Description                  | Calling function |
|----------------------|------------------------------|------------------|
| ./Config.sh | Configuration file | `sim.getConfig()` |
| ./param.txt | Parameter file | `sim.getParameters()` |
| ./ics.hdf5  | Initial conditions | |
| ./output_list | List of output times | `sim.getOutputList()` |
| ./source_list | List of sources for SPRAI | `sim.getSources()` |
| ./output    | Output directory |  |
| ./output/snap_000.hdf5 | Snapshot file | `sim.getSnapshot(0)` |
| ./output/sink_snap_000 | Sink particle snapshot | `sim.getSink(0)` |

A simulation object can be created easily:
```python
import arepy as apy

sim = apy.files.simulation('./simulation/directory')
```
Each of the simulation files can be called as described in the above table. For example, getting masses of all particles in the zeroth snapshot can be done as:
```python
snap = sim.getSnapshot(0)
mass = snap.getProperty('Masses')
```

