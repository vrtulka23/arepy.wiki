A simple project can be setup i.e. as follows:

```python
import arepy as apy

class project(apy.scripy.project):
    def init(self):

        units = {'length':apy.const.pc*13,'time':apy.const.kyr}
        job = {'nodes':3,'proc':16,'time':'48:00:00','type':'standard'}

        directory = '/home/hd/hd_hd/hd_wd148/wspop3/200_T10'
        self.sims['204'] = {
            'name':'T10_RT','setup':'new','type':'radiation',
            'dir': directory, 'units':units, 'job': job,
            'opt':{'TimeBetSnapshot':1e-2, 'cpySim':103, 'cpySnap':63,'SinkRadiusAU':10},
        }
        self.sims['205'] = {
            'name':'T10_RTP','setup':'new','type':'pressure',
            'dir': directory, 'units':units, 'job': job,
            'opt':{'TimeBetSnapshot':1e-2, 'cpySim':103, 'cpySnap':63,'SinkRadiusAU':10},
        }
        self.sims['206'] = {
            'name':'T10_RTr','setup':'new','type':'skiprad',
            'dir': directory, 'units':units, 'job': job,
            'opt':{'TimeBetSnapshot':1e-2, 'cpySim':103, 'cpySnap':63,'SinkRadiusAU':10},
        }
        self.sims['207'] = {
            'name':'T10_RTPr','setup':'new','type':'skiprad_pressure',
            'dir': directory, 'units':units, 'job': job,
            'opt':{'TimeBetSnapshot':1e-2, 'cpySim':103, 'cpySnap':63,'SinkRadiusAU':10},
        }
```