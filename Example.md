```python
#!/usr/bin/env python2.7
from pypeflow.controller import PypeThreadWorkflow
from pypeflow.data import PypeLocalFile, makePypeLocalFile, fn
from pypeflow.task import PypeTask, PypeThreadTaskBase
import os, sys, logging
logging.basicConfig()
log = logging.getLogger()
log.setLevel(logging.DEBUG)

def system(call, check=False):
    log.debug('$(%s)' %repr(call))
    rc = os.system(call)
    msg = "Call %r returned %d." % (call, rc)
    if rc:
        log.warning(msg)
        if check:
            raise Exception(msg)
    else:
        log.debug(msg)
    return rc

def create():
    foo = makePypeLocalFile(os.path.join('.', "foo"))

    @PypeTask(inputs = [],
              outputs =  {"name": foo},
              TaskType = PypeThreadTaskBase,
              URL = "task://localhost/func" )
    def func(self):
        system("touch %s" % fn(self.name))
    return func

def main():
    wf = PypeThreadWorkflow()
    wf.addTasks([create()])
    wf.refreshTargets(updateFreq = 1)

main()
```