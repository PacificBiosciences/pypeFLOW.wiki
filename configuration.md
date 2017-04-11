# (Work in Progress)
## This page will be updated when we have code to read .ini files. It is just a holding place for now.

## Running on a local disk
```ini
[General]
use_tmpdir = true

# Or if you want a specific root directory,
use_tmpdir=/scratch
```
## "blocking" process-watcher
### local
```ini
[General]
pwatcher_type = blocking
job_type = string
job_queue = /bin/bash -c "${CMD}" > "${STDOUT_FILE}" 2> "${STDERR_FILE}"
```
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