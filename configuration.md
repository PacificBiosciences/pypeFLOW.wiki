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
### SGE/qsub
```ini
job_queue =  qsub -S /bin/bash -sync y -V -q myqueue -N ${JOB_ID}
  -o "${STDOUT_FILE}"
  -e "${STDERR_FILE}"
  -pe smp ${NPROC}
  "${CMD}"
```
### LSF
```ini
job_queue = qsub -K -q myqueue -J ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} ${CMD}
```
The `-K` will make it a blocking call.

### PBS
Include `-W block=T` or `-W block=true`

### Slurm/sbatch
Try using `srun` instead of `sbatch`.
```ini
job_queue = srun -p myqueue -J ${JOB_ID} -o ${STDOUT_FILE} -e ${STDERR_FILE} ${CMD}
```
(untested)

## Running on a local disk
```ini
use_tmpdir = true

# Or if you want a specific root directory,
use_tmpdir=/scratch
```
But note that running in a tmpdir might hinder your debugging. It is better to do this only as an optimization, after all else is working.