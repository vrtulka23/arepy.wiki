A simple snapshot object can be created by calling

```python
include arepy as apy

snap = apy.files.snap('./snapshot/directory/snap_010.hdf5')
```

## Header

Accessing any value from the snapshot header can be done as follows
```python
snap.getHeader('Time')
```
If snapshots are divided into sub-files one can acces the sub-file values using a `fid` option
```python
snap.getHeader('NumPart_ThisFile',fid=3)
```

## Properties

The native `Arepo` snapshots store only the most important properties of the Voronoi cells like: masses, coordinates, internal energy, chemical abundances, ionization rates and fluxes. One can use these out of the box. However, with `Arepy` one can get without any difficult programming also properties that are much more complex.

There are two types of properties:

* Simple properties that can be calculated directly are defined in `files/snapSimple.py`. 
* Complex properties, that are composed using simple properties are defined in `files/snapComplex.py`

Each property can be called as a dictionary with the following form:

```python
{'name':'Property', 'ptype':0, ... }
```

where `ptype` stands for the Arepo particle type. If `ptype` is not given it is automatically set to 0 (gas particles). For convenience, simple gas properties can be also called only by their string names. For example in the above case one can use simply a string: `'Property'`.

### Simple properties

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
data = snap.getProperty([
    'Masses',
    'Temperature',
    {'name':'Coordinates','ptype':5},
])
print(data['Masses'])
```

The returned `data` is a dictionary with property names as keys and corresponding results as values.

### Complex properties

Complex properties use combinations of simple properties and often require some additional options. For example this query selects indexes of particles within the box centered around the point `[0.5,0.5,0.5]` and unit side:

```python
box = apy.coord.box(1,[0.5,0.5,0.5])
ids = snap.getProperty({'name':'BoxRegion','box':box})
```

Variable `ids` is list of boolean selectors that can be subsequently used to get properties only for specific particles within the corresponding region using a special option `ids`. For example, selecting masses and coordinates of particles from the above box region could be done as:

```python
data = snap.getProperty(['Masses','Coordinates'],ids=ids)
```