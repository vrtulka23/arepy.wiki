A simple snapshot object can be created by calling

```python
include arepy as apy

snap = apy.files.snap('./snapshot/directory/snap_010.hdf5')
```

The native `Arepo` snapshots store only the most important properties of the Voronoi cells like: masses, coordinates, internal energy, chemical abundances, ionization rates and fluxes. One can use these out of the box. However, with `Arepy` one can get without any difficult programming also properties that are much more complex.

There are two types of properties:

* Simple properties that can be calculated directly are defined in `files/snapSimple.py`. 
* Complex properties, that are composed using simple properties are defined in `files/snapComplex.py`

Each property can be called as a dictionary with the following form:

```python
{'name':'Property','ptype':0, ...other... }
```

where ptype stands for the Arepo particle type. If ptype is not given it is defaultly set to 0 (gas). For convenience, simple gas properties can be also called only by their string names, for example as `'Property'`.

## Simple properties

It is straightforward to call simple properties from a snapshot. For example

```python
masses = snap.getProperty('Masses')
```

is equal to

```python
masses = snap.getProperty({'name':'Masses','ptype':0})
```

One can even call multiple properties at once simply by asking for an array of properties

```python
masses,coordinates = snap.getProperty([
    'Masses',
    {'name':'Coordinates','ptype':5},
])
```

## Complex properties

Complex properties use combinations of simple properties and often require some additional options. For example this query creates a projected image of the gas NumberDensity:

```python
img = snpa.getProperty({'name':'BoxRegion','box':[xmin,xmax,ymin,ymax,zmin,zmax]})
```