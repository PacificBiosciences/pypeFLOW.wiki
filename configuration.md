# (Work in Progress)
```ini
[General]
...
```
## This page will be updated when we have code to read .ini files. It is just a holding place for now.

## "blocking" process-watcher
### local
```ini
pwatcher_type = blocking
job_type = string
job_queue = /bin/bash -c "${CMD}" > "${STDOUT_FILE}" 2> "${STDERR_FILE}"
```

For other calls, simply change `job_queue = ...`.
### qsub
```ini
job_queue =  qsub -S /bin/bash -sync y -V -q myqueue -N ${JOB_ID}
  -o "${STDOUT_FILE}"
  -e "${STDERR_FILE}"
  -pe smp ${NPROC}
  "${CMD}"
```

### sbatch
```ini
job_queue = sbatch -p myqueue -J ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} ${CMD}
```

## Running on a local disk
```ini
use_tmpdir = true

# Or if you want a specific root directory,
use_tmpdir=/scratch
```
But note that running in a tmpdir might hinder your debugging. It is better to do this only as an optimization, after all else is working.