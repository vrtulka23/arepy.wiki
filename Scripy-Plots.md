A simple plot within the project can be created by typing

```bash
ggr --init-plot <name>
```
where `<name>` is the name of the plot collections. This will create a plot within the `plots` folder of the project with a simple structure.

First one needs to load `arepy` and other Python libraries, i.e. `numpy`
```python
import arepy as apy
import numpy as np
```
Then we create a main plot class by inheriting the functionality of the `arepy.scripy.plot` class.
```python
class plot(apy.scripy.plot):
    def init(self):
        self.opt['simOpt'] = {
            'initUnitsNew': {'length':apy.const.au},
            'initImages':True,
            'initSinks':True,
        }
```
This class can be directly used as a plot, or as in the above example it will only store some initialization variables for all plots within the particular collection. All other plots within the plot collection inherit the main plot class `plot` and can use all its initialization.
```python
class plotTest(plot):
    def init(self):
        super().init()
        self.setProcessors( 14 )
        self.setGroups(['names','sim','snaps'],[
            ('114', 114, range(300,397) ),
        ])
        nFig = len(self.grps['114'].opt['snaps'])
        self.setFigure(1,2,nFig,debug=True,show=True,movie=False)
        self.opt['bins'] =  300
```
The particular plot scripts go into the function `plot()`.
```python
    def plot(self):
        for grp in self.grps.items():
            sim = self.proj.getSimulation(grp.opt['sim'],**self.opt['simOpt'])
            grp.addSnapshot(sim,grp.opt['snaps'])

            sp = self.fig.getSubplot(0,0,title='n (cm$^{-2}$)',   
                                     xlabel='x (au)',ylabel='y (au)')

            center = [0.15,0.15,0.15]
            grp.setTransf(size=5e-4,center=center,origin=center)
            grp.setProjection(sp,'NumberDensity',normType='log',norm='ndens',
                              cache=False ,bins=self.opt['bins'])
```
This particular case uses a build in routines for the projection of the number density, however, it is possible to define also custom parallelized routines. In the below example we create a simple plot generated from the snapshot group indexes.
```python
            sp = self.fig.getSubplot(0,1,title='Test',   
                                     xlabel='x',ylabel='$x^2$')

            data = grp.foreach(getTest)
            sp.addPlot(data['x'],data['y'])

def getTest(item):
    i = item.index
    return {
        'x':i,
        'y':i**2
```
Notice that the function `getTest(item)` has to be defined as a local function. This is necessary, because Python can use parallel threads only with functions that are defined locally.