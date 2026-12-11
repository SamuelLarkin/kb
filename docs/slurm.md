# SLURM

## Errors

### CUDA out of Memory

`torch.OutOfMemoryError`: CUDA out of memory.
Tried to allocate 256.00 MiB.
GPU 0 has a total capacity of 79.18 GiB of which 166.31 MiB is free.
Including non-PyTorch memory, this process has 79.01 GiB memory in use.
Of the allocated memory 78.50 GiB is allocated by PyTorch, and 1.28 MiB is reserved by PyTorch but unallocated.
If reserved but unallocated memory is large try setting PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True to avoid fragmentation.
See documentation for Memory Management (https://pytorch.org/docs/stable/notes/cuda.html#environment-variables)

## Access Internet from a Node

### GPSC-C

```sh
export https_proxy=http://webproxy.collab.science.gc.ca:8888
export http_proxy=http://webproxy.collab.science.gc.ca:8888
```

### GPSC

```sh
export https_proxy=http://webproxy.science.gc.ca:8888
export http_proxy=http://webproxy.science.gc.ca:8888
```

## Job Command and Information

### Update a job

Add a dependency to run a job after another job.

```sh
scontrol update jobid=<JOB_ID> dependency=afterok:<PREVIOUS_JOB_ID>
```

Add dependencies to multiple jobs

```sh
scontrol \
  update \
    jobid=$(seq -s, 15882 15893) \
    dependency=afterok:$(seq -s: 15754 15766)
```

Change the time limit.

```sh
scontrol update jobid=<JOB_ID> TimeLimit=<NEW_TIMELIMIT>
```

Change the number of maximum concurrent tasks.

```sh
scontrol update jobid=<JOB_ID> ArrayTaskThrottle=0
```

### A Scriptless Job

[Running a binary without a top level script in SLURM](https://stackoverflow.com/a/33402070)

```sh
 sbatch \
   --time=00:20:00 \
   --partition=TrixieMain,JobTesting \
   --account=dt-mtp \
   --nodes=1 \
   --ntasks-per-node=1 \
   --cpus-per-task=40 \
   --mem=40G \
   --wrap='time python -m sockeye.translate --output-type json --batch-size 32 --models base_model --input corpora/validation.en --use-cpu > model/decode.output.0.00000.json'
```

### Job's Information

List detailed information for a job (useful for troubleshooting):

```sh
scontrol show jobid --details <JOB_ID>
```

```
JobId=403641 JobName=HoC-CL.training
   UserId=larkins(171967808) GroupId=larkins(171967808) MCS_label=N/A
   Priority=68528 Nice=0 Account=dt-mtp QOS=normal
   JobState=PENDING Reason=ReqNodeNotAvail,_Reserved_for_maintenance Dependency=(null)
   Requeue=1 Restarts=1 BatchFlag=1 Reboot=0 ExitCode=0:0
   DerivedExitCode=0:0
   RunTime=00:00:00 TimeLimit=12:00:00 TimeMin=N/A
   SubmitTime=2024-01-19T04:39:27 EligibleTime=2024-01-19T04:41:28
   AccrueTime=2024-01-19T04:41:28
   StartTime=2024-01-21T14:30:00 EndTime=2024-01-22T02:30:00 Deadline=N/A
   SuspendTime=None SecsPreSuspend=0 LastSchedEval=2024-01-19T10:13:15
   Partition=TrixieMain AllocNode:Sid=hn2:20782
   ReqNodeList=(null) ExcNodeList=cn119
   NodeList=(null)
   BatchHost=cn120
   NumNodes=1 NumCPUs=24 NumTasks=4 CPUs/Task=6 ReqB:S:C:T=0:0:*:*
   TRES=cpu=24,mem=96G,node=1,billing=24,gres/gpu=4
   Socks/Node=* NtasksPerN:B:S:C=4:0:*:* CoreSpec=*
   MinCPUsNode=24 MinMemoryNode=96G MinTmpDiskNode=0
   Features=(null) DelayBoot=00:00:00
   OverSubscribe=OK Contiguous=0 Licenses=(null) Network=(null)
   Command=/gpfs/projects/DT/mtp/models/HoC-ContinualLearning/nmt/tools/train.sh
   WorkDir=/gpfs/projects/DT/mtp/models/HoC-ContinualLearning/nmt/en2fr/baseline_initial
   Comment=House of Commons Continual Learning NMT training
   StdErr=/gpfs/projects/DT/mtp/models/HoC-ContinualLearning/nmt/en2fr/baseline_initial/HoC-CL.training-403641.out
   StdIn=/dev/null
   StdOut=/gpfs/projects/DT/mtp/models/HoC-ContinualLearning/nmt/en2fr/baseline_initial/HoC-CL.training-403641.out
   Power=
   TresPerNode=gpu:4
```

Find out where a job will run

```sh
scontrol show job <JOB_ID>
```

### Tabulate the Information of Queued jobs

If you are running a lot of jobs and need to inspect some of them for some feature, example, what command they will run, use `mlr`.

```
squeue --Format='JobID' --user=$USER --noheader \
| \parallel 'scontrol --oneliner show job {}' \
| sed 's/ /,/g' \
| mlr --opprint cat \
| less
```

### Stats of a job

Get some stats about a job that ran on `Slurm`.
Get stats about a job that has finished.

```sh
sacct --long --jobs=<JOB_ID>
sacct -l -j <JOB_ID>
```

```sh
seff 112610
```

```
Job ID: 112610
Cluster: trixie-rhel9
User/Group: larkins/larkins
State: COMPLETED (exit code 0)
Nodes: 1
Cores per node: 32
CPU Utilized: 00:02:17
CPU Efficiency: 3.79% of 01:00:16 core-walltime
Job Wall-clock time: 00:01:53
Memory Utilized: 2.78 GB
Memory Efficiency: 6.96% of 40.00 GB
```

### Manual Requeueing

```sh
scancel --signal=USR1 <job_id>
```

## Cluster information

See what the nodes really offer.

```sh
scontrol show nodes
```

```
NodeName=cn136 Arch=x86_64 CoresPerSocket=16
   CPUAlloc=0 CPUTot=64 CPULoad=0.01
   AvailableFeatures=(null)
   ActiveFeatures=(null)
   Gres=gpu:4
   NodeAddr=cn136 NodeHostName=cn136
   OS=Linux 3.10.0-1160.62.1.el7.x86_64 #1 SMP Tue Apr 5 16:57:59 UTC 2022
   RealMemory=192777 AllocMem=0 FreeMem=176763 Sockets=2 Boards=1
   State=IDLE ThreadsPerCore=2 TmpDisk=0 Weight=1 Owner=N/A MCS_label=N/A
   Partitions=JobTesting
   BootTime=2023-09-21T07:56:52 SlurmdStartTime=2023-09-21T07:57:17
   CfgTRES=cpu=64,mem=192777M,billing=64,gres/gpu=4
   AllocTRES=
   CapWatts=n/a
   CurrentWatts=0 AveWatts=0
   ExtSensorsJoules=n/s ExtSensorsWatts=0 ExtSensorsTemp=n/s
```

See the information of an upcoming maintenance.

```sh
scontrol show reservation
```

```
ReservationName=maintenance2 StartTime=2024-01-19T14:30:00 EndTime=2024-01-21T14:30:00 Duration=2-00:00:00
   Nodes=cn[104-136] NodeCnt=33 CoreCnt=1056 Features=(null) PartitionName=(null) Flags=MAINT,IGNORE_JOBS,SPEC_NODES,ALL_NODES
   TRES=cpu=2112
   Users=root Accounts=(null) Licenses=(null) State=INACTIVE BurstBuffer=(null) Watts=n/a

ReservationName=maintenance3 StartTime=2024-02-03T14:30:00 EndTime=2024-02-05T14:30:00 Duration=2-00:00:00
   Nodes=cn[104-136] NodeCnt=33 CoreCnt=1056 Features=(null) PartitionName=(null) Flags=MAINT,IGNORE_JOBS,SPEC_NODES,ALL_NODES
   TRES=cpu=2112
   Users=root Accounts=(null) Licenses=(null) State=INACTIVE BurstBuffer=(null) Watts=n/a
```

### Available Partitions

```sh
sinfo
```

```sh
PARTITION          AVAIL  TIMELIMIT  NODES  STATE NODELIST
SynthiaCPU-Preempt    up   12:00:00     14   idle cn[101-114]
SynthiaGPU-Preempt    up   12:00:00      1  drain gn204
SynthiaGPU-Preempt    up   12:00:00      2  alloc gn[201-202]
SynthiaGPU-Preempt    up   12:00:00      1   idle gn203
JobTesting            up    1:00:00      2   idle cn[115-116]
```

### My Account

```sh
sacctmgr show associations | grep ${USER}
```

Alternatively:

```sh
sacctmgr show user withassoc where user=$USER format=account%20,user,defaultaccount
```

```sh
   Account       User   Def Acct
---------- ---------- ----------
   dt-base    larkins    dt-base
```

### Compute Capabilities

```sh
sbatch \
  --partition=JobTesting \
  --gres=gpu:1 \
  --time=00:10:00 \
  --cpus-per-task=1 \
  --tasks-per-node=1 \
  --nodes=1 \
  --mem=1G \
  --wrap='nvidia-smi --query-gpu=compute_cap'
```

```
compute_cap
7.0

```

### Node's Specs

Get node's specs.

```sh
sinfo --Node --responding --long
sinfo -N -r -l
```

| NODELIST | NODES | PARTITION    | STATE   | CPUS |  S:C:T | MEMORY | TMP_DISK | WEIGHT | AVAIL_FE | REASON |
| :------- | ----: | :----------- | :------ | ---: | -----: | -----: | -------: | -----: | -------: | :----- |
| cn101    |     1 | TrixieMain\* | drained |   64 | 2:16:2 | 192777 |        0 |      1 |   (null) | update |
| cn102    |     1 | TrixieMain\* | mixed   |   64 | 2:16:2 | 192777 |        0 |      1 |   (null) | none   |
| cn110    |     1 | TrixieMain\* | mixed   |   64 | 2:16:2 | 192777 |        0 |      1 |   (null) | none   |
| cn118    |     1 | TrixieMain\* | idle    |   64 | 2:16:2 | 192777 |        0 |      1 |   (null) | none   |
| cn119    |     1 | TrixieMain\* | idle    |   64 | 2:16:2 | 192777 |        0 |      1 |   (null) | none   |
| cn125    |     1 | TrixieMain\* | idle    |   64 | 2:16:2 | 192777 |        0 |      1 |   (null) | none   |

### Cluster Usage

Find the cluster usage per user.

```sh
sreport user top start=2020-06-01 end=2020-06-30 -t percent
```

```
--------------------------------------------------------------------------------
Top 10 Users 2020-06-01T00:00:00 - 2020-06-29T23:59:59 (2505600 secs)
Usage reported in Percentage of Total
--------------------------------------------------------------------------------
  Cluster     Login     Proper Name         Account      Used   Energy
--------- --------- --------------- --------------- --------- --------
   trixie  stewartd         Stewart            ai4d    24.23%    0.00%
   trixie   larkins          Larkin            ai4d    23.75%    0.00%
   trixie   ryczkok          Ryczko             sdt     3.07%    0.00%
   trixie      guoh             Guo    ai4d-core-06     0.16%    0.00%
   trixie       loc              Lo            ai4d     0.13%    0.00%
   trixie   valdesj          Valdes              dt     0.00%    0.00%
   trixie       xip              Xi              dt     0.00%    0.00%
   trixie     asadh                        covid-02     0.00%    0.00%
   trixie     paulp            Paul            ai4d     0.00%    0.00%
   trixie    ebadia           Ebadi              dt     0.00%    0.00%
```

### Allocated Hostnames of a Multinode Job

Get a list of hostnames allocated to a multi node job.

```sh
scontrol show hostnames $SLURM_NODELIST
```

```
cn101
cn102
cn103
cn104
```

## GPSC5

### SSH to a Worker Node

This is an example command to connect to a worker node on GPSC5

```sh
srun --overlap --pty --jobid=<JOB_ID> bash -l
```

Example of connecting to a GPU running job on GPSC5.

```sh
srun --overlap --gres=gpu:1 --nodes=1 --ntasks=1 --mem-per-cpu=0 --pty --oversubscribe --jobid=<SLURM_JOB_ID> /bin/bash -l
```

```sh
srun \
  --overlap \
  --oversubscribe \
  --pty \
  --gres=gpu:0 \
  --nodes=1 \
  --ntasks=1 \
  --mem-per-cpu=0 \
  --jobid=<JOB_ID> \
  /bin/bash -l
```

## GPSCC

### Script Example

The following example uses multiple nodes.

```sbatch
#!/bin/bash

#SBATCH --job-name=train
#SBATCH --partition=gpu_a100
#SBATCH --account=nrc_ict__gpu_a100

#SBATCH --time=2880

##IMPORTANT: `#SBATCH --ntasks-per-node=2`  MUST match  `#SBATCH --gres=gpu:2`
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=2
#SBATCH --gres=gpu:2

#SBATCH --output=%x-%j.out
#SBATCH --error=%x-%j.err
#SBATCH --open-mode=append
#SBATCH --mail-user==tes001
#SBATCH --mail-type=NONE

#SBATCH --signal=B:15@30


ulimit -v unlimited

cd /home/tes001/DT/tes001/
source ./SETUP_PT2.source
cd /home/tes001/DT/tes001/LJSpeech-1.1/PT2

srun everyvoice train text-to-spec --devices 2 --nodes 1 config/everyvoice-text-to-spec.yaml
```

### Sleeper Job

Start a sleeper job

```sh
psub -N sleeper -Q nrc_ict -gpu 'sleep 3600'
```

### Connect to Node

```sh
srun \
  --overlap \
  --oversubscribe \
  --pty \
  --nodes=1 \
  --ntasks=1 \
  --mem-per-cpu=0 \
  --jobid=<JOB_ID> \
  /bin/bash -l
```

## Synthia

### Request Full GPU

`--gres=gpu:nvidia_h100:1` or `--gpus-per-task=nvidia_h100:1` to explicitly request the full resources of an NVIDIA H100.

`--gres=gpu:1` will provide you with the first available GPU resource which may be a MIG profile or a full H100, depending upon resource availability.

## Running pytorch on Multiple Nodes

### Accelerate/HuggingFace Specific

```sh
#!/bin/bash

# [SLURM/ACCELERATE](https://github.com/huggingface/accelerate/blob/main/examples/slurm/submit_multinode.sh)
# [MNIST](https://huggingface.co/blog/pytorch-ddp-accelerate-transformers)

#SBATCH --partition=TrixieMain
#SBATCH --account=dt-mtp

#SBATCH --job-name=MNIST.distributed

#SBATCH --time=12:00:00
#SBATCH --nodes=2
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=8
##SBATCH --gres=gpu:4
##SBATCH --gpus-per-task=4
#SBATCH --gpus-per-node=4

#SBATCH --output=%x-%j.out
#SBATCH --signal=B:USR1@30
#SBATCH --requeue

# Requeueing on Trixie
# [source](https://www.sherlock.stanford.edu/docs/user-guide/running-jobs/)
# [source](https://hpc-uit.readthedocs.io/en/latest/jobs/examples.html#how-to-recover-files-before-a-job-times-out)

function _requeue {
   echo "BASH - trapping signal 10 - requeueing $SLURM_JOB_ID"
   date
   # This would allow to generically requeue any job but since we are using XLM
   # which is slurm aware, XLM could save its model before requeueing.
   scontrol requeue "$SLURM_JOB_ID"
}

if [[ -n "$SLURM_JOB_ID" ]]; then
   trap _requeue USR1
fi


# Keep a copy of the code in case it changes between runs.
head -n 112312 "${BASH_SOURCE[0]}" my_huggingface_trainer.py

# Setup your working environment.
source setup_env.sh ""

# These are required to setup the distributed framework.
export TQDM_MININTERVAL=90
head_node_ip=$(scontrol show hostnames "$SLURM_JOB_NODELIST" | head -n 1)
readonly head_node_ip
readonly head_node_port=$(( SLURM_JOB_ID % (50000 - 30000 + 1 ) + 30000 ))
export launcher="accelerate launch \
  --mixed_precision=fp16 \
  --num_processes=$((SLURM_NNODES * SLURM_GPUS_ON_NODE)) \
  --num_machines=$SLURM_NNODES \
  --num_cpu_threads_per_process=$SLURM_CPUS_PER_TASK \
  --rdzv_backend=c10d \
  --main_process_ip=$head_node_ip \
  --main_process_port=$head_node_port \
  --machine_rank=$SLURM_NODEID \
  "

# Dump the environment.
( set -o posix ; set )


function task {
# NOTE: You may have to provide options to your script to detect nodes/GPUs `--trainer.num_nodes="$SLURM_NNODES"`.
  srun $launcher my_huggingface_trainer.py
# or
  srun $launcher -m my_python_module
}

# WARNING: You must send your task in the background in order for the requeueing mechanism to work.
task &
wait
```

Question: using pytorch lightining using multiple nodes and multiple gpu per node

To train a PyTorch Lightning model across multiple nodes with multiple GPUs per node, configure the `Trainer` with the appropriate parameters.
Use the `accelerator="gpu"`, devices to specify the number of GPUs per node, `num_nodes` to define the total number of nodes, and `strategy="ddp"` for distributed data parallelism.
For example, to train on 32 GPUs across 4 nodes with 8 GPUs per node, the configuration would be:

```python
trainer = Trainer(
    accelerator="gpu",
    devices=8,
    num_nodes=4,
    strategy="ddp",
    max_epochs=10
)
```

This setup leverages PyTorch Lightning's built-in DDP support to manage distributed training across nodes.
The devices parameter can also be set to "auto" to automatically detect available GPUs.

When using a job scheduler like SLURM, ensure the job script requests the correct resources.
For a 4-node setup with 8 GPUs per node, the SLURM header should include:

```
#SBATCH --nodes=4
##SBATCH --gres=gpu:8
##SBATCH --gpus-per-task=8
#SBATCH --gpus-per-node=8
#SBATCH --ntasks-per-node=8
```

The `srun` command should launch the training script, and PyTorch Lightning will automatically use environment variables like `SLURM_NTASKS` and `SLURM_NODEID` to coordinate the training process across nodes.
It is also recommended to disable file locks in the environment to prevent initialization issues when the same environment is accessed from multiple nodes simultaneously.

For cluster-specific configurations, such as on Jean-Zay, use `--ntasks-per-node=8` to assign one task per GPU and ensure exclusive node reservation for full memory access.
Additionally, set NCCL-related environment variables to avoid communication conflicts between GPUs, such as export `NCCL_DEBUG=INFO` for debugging connectivity issues.

## Submitting on Multiple Cluster

On GPSC, we can now submit up to 1000 6 hour-job with `#SBATCH --qos=low`.

```sh
sbatch \
  --time=00:10:00 \
  --clusters=gpsc5,gpsc6,gpsc7,gpsc8 \
  --account=${NRC_RC} \
  --partition=standard \
  myjob.sh
```

## Template.slurm

### Sending task to the background?

Is it really necessary to send the task to the background in order to get bash to properly trap the requeueing signal?

In a sbatch script for slurm do I need to send my job in the background if I'm using srun or srun will properly handle signal been sent to the job?
No, you generally do not need to send jobs in the background if you are using srun directly within a batch script, as srun properly handles signal propagation to the job step.

By default, when you use srun, the batch script blocks until the srun command completes. This allows the batch script to act as the parent process that receives signals from Slurm (such as SIGTERM or custom signals defined via --signal) and allows those signals to propagate correctly to the child processes managed by srun.

- Signal Propagation: Slurm sends signals to the job's main batch step.
  If srun is used, these signals are propagated to the job step, ensuring the process receives them (e.g., for graceful cleanup or interruption).
- Backgrounding Risks: Running srun in the background (using &) without proper handling can lead to issues where the batch script exits before the background job finishes, or where signals are not intercepted correctly by the shell to manage the background process.
- Exception: If you are running a command directly in the batch script without srun (e.g., python script.py), that command becomes a child process of the batch script. In this case, the batch script must explicitly trap signals and forward them to the child process, or the child process might not receive the signal correctly.
  Using srun avoids this complexity.

In summary, using srun is the recommended way to manage job steps in a batch script because it ensures proper resource allocation, signal handling, and output management without requiring background execution tricks.

#### Test

Using a simple sleeper script, it looks like bash was able to trap the signal and requeue.

```sh title="will_it_requeue.slurm"
source utils.sh  # enable_automatic_requeueing()
enable_automatic_requeueing
sleep 3600
```

Using the sleeper job and a shorter runtime than the sleep, the job gets automatically requeued.

```sh
sbatch --partition=standard --account=nrc_ict --time=00:02:00 --gpus-per-node=0  will_it_requeue.slurm
```

### Fullest

This version contains all the bell & whistle for maximum tracking.

```sh
#!/bin/bash
# vim:syntax=bash:

# sbatch WMT2025_eval.slurm

#SBATCH --job-name=WMT25.eval
#SBATCH --comment="Official WMT2025 LRSL eval script"

# Find your accounts and partitions with the following commands:
# sacctmgr show user withassoc format=account,user,defaultaccount where user=$USER
# sinfo

# Trixie
#SBATCH --account=dt-mtp
#SBATCH --partition=TrixieMain,JobTesting
# On GPSC7
##SBATCH --account=nrc_ict__gpu_a100
##SBATCH --partition=gpu_a100
# On GPSC5
##SBATCH --account=nrc_ict__gpu_v100
##SBATCH --partition=gpu_v100
# On GPSC-C
##SBATCH --account=nrc_ict__gpu_a100
##SBATCH --partition=gpu_a100
##SBATCH --comment="image=nrc/nrc_all_default_ubuntu-22.04-amd64_latest"
##SBATCH --comment="image=registry.maze-c.collab.science.gc.ca/sschpcs/generic-job:ubuntu22.04_master"

#SBATCH --time=12:00:00
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=32
##SBATCH --gres=gpu:1
##SBATCH --gpus-per-task=1
#SBATCH --gpus-per-node=1
#SBATCH --mem=6G

# Append to the log file otherwise when your job gets requeued, you will lose your previous logs.
#SBATCH --open-mode=append
# log file will be named <job_name>-<job_id>.out
#SBATCH --output=%x-%j.out

# Tell SLURM you would like to requeue your job if not completed.
#SBATCH --requeue
# Ask SLURM to tell your code it is about to kill your job.
#SBATCH --signal=B:USR1@30

# Fix SLURM environment variables.
SLURM_JOB_CPUS_PER_NODE=${SLURM_JOB_CPUS_PER_NODE%%(*)}   # '24(x2)' => '24'
SLURM_JOB_CPUS_PER_NODE_PACK_GROUP_0=${SLURM_JOB_CPUS_PER_NODE_PACK_GROUP_0%%(*)}   # '24(x2)' => '24'
SLURM_STEP_TASKS_PER_NODE=${SLURM_STEP_TASKS_PER_NODE%%(*)}   # '4(x2)' => '4'
SLURM_TASKS_PER_NODE=${SLURM_TASKS_PER_NODE%%(*)}   # '4(x2)' => '4'

# NOTE: We set OMP_NUM_THREADS or else we get the following Warning:
# WARNING:torch.distributed.run:
# *****************************************
# Setting OMP_NUM_THREADS environment variable for each process to be 1 in
# default, to avoid your system being overloaded, please further tune the
# variable for optimal performance in your application as needed.
# *****************************************
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK:-$(nproc)}

# If reserved but unallocated memory is large try setting
# PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True to avoid fragmentation.
# See documentation for Memory Management
# (https://pytorch.org/docs/stable/notes/cuda.html#environment-variables)
#PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

# Requeueing on Trixie
# [source](https://www.sherlock.stanford.edu/docs/user-guide/running-jobs/)
# [source](https://hpc-uit.readthedocs.io/en/latest/jobs/examples.html#how-to-recover-files-before-a-job-times-out)
function _requeue {
   echo "BASH - trapping signal 10 - requeueing $SLURM_JOB_ID"
   date
   # This would allow to generically requeue any job but since we are using XLM
   # which is slurm aware, XLM could save its model before requeueing.
   scontrol requeue "$SLURM_JOB_ID"
}

if [[ -n "$SLURM_JOB_ID" ]]; then
  declare -a FORMAT_STRING=(
    JobID
    Submit
    Start
    End
    Elapsed
    ExitCode
    State
    CPUTime
    MaxRSS
    MaxVMSize
    MaxDiskRead
    MaxDiskWrite
    AllocCPUs
    AllocTRES%-50
    NodeList
    JobName%-30
    Comment%-80
  )
  SACCT_FORMAT=$(IFS=","; echo "${FORMAT_STRING[*]}")
  export SACCT_FORMAT
  trap "sacct --jobs $SLURM_JOB_ID --format=$SACCT_FORMAT" 0
  trap _requeue USR1
  unset FORMAT_STRING
fi

head -n 123123 "${BASH_SOURCE[0]}" >&2


# Output debugging information
function debug_info {
  echo "DEBUGGING INFO" >&2

  {
    date
    hostname
    uname --all
    cat /etc/issue
    pwd
    command -v python
    # [How to list variables declared in script in bash?](https://stackoverflow.com/a/1305273)
    # In section SHELL BUILTIN COMMANDS (in the set section) it says: "In
    # posix mode, only shell variables are listed."
    ( set -o posix; set; )
    tr ":" "\n" <<< "$LD_LIBRARY_PATH"
    # What conda/uv environment are we in?
    # Record all package versions.
    if [[ -n "$VIRTUAL_ENV" ]]; then
      echo "VENV: $VIRTUAL_ENV"
      command -v uv
      uv pip list
      uv pip freeze
    fi
    if [[ -n "$CONDA_DEFAULT_ENV" ]]; then
      command -v conda
      conda env export
    fi
  } >&2

  {
    # What GPU id is assigned to this job.
    nvidia-smi --list-gpus
    nvidia-smi
  } | sed 's/^/   /' >&2

  echo "DEBUGGING INFO END"
  echo;echo;echo
}

# GPSC
# [[ $JOBCTL_SLURM_CELLS =~ gpsc[^3] ]] && export https_proxy=http://webproxy.science.gc.ca:8888
# [[ $JOBCTL_SLURM_CELLS =~ gpsc[^3] ]] && export http_proxy=http://webproxy.science.gc.ca:8888
# GPSC-C
# [[ $JOBCTL_SLURM_CELLS =~ gpscc3 ]] && export https_proxy=http://webproxy.collab.science.gc.ca:8888
# [[ $JOBCTL_SLURM_CELLS =~ gpscc3 ]] && export http_proxy=http://webproxy.collab.science.gc.ca:8888
export TQDM_MININTERVAL=90
head_node_ip=$(scontrol show hostnames "$SLURM_JOB_NODELIST" | head -n 1)
readonly head_node_ip
readonly head_node_port=$(( SLURM_JOB_ID % (50000 - 30000 + 1 ) + 30000 ))


source venv/bin/activate ""

# Call this after you have setup your environemnt and all your local variables
debug_info

function task {
  command time --portability lm_eval \
    --model hf \
    --model_args pretrained=unsloth/Qwen2.5-3B-Instruct-unsloth-bnb-4bit \
    --tasks sorbian \
    --device cuda:0 \
    --batch_size 8 \
    --output_path baseline_output_sorbian \
    --log_samples
}

# WARNING: You must send your task in the background in order for the requeueing mechanism to work.
task &
wait
```

### Simple with Requeueing

```sh
#!/bin/bash

#SBATCH --job-name=WMT25.eval
#SBATCH --comment="Official WMT2025 LRSL eval script"

# Find your accounts and partitions with the following commands:
# sacctmgr show user withassoc format=account,user,defaultaccount where user=$USER
# sinfo

# Trixie
#SBATCH --account=dt-mtp
#SBATCH --partition=TrixieMain,JobTesting
# On GPSC7
##SBATCH --account=nrc_ict__gpu_a100
##SBATCH --partition=gpu_a100
# On GPSC5
##SBATCH --account=nrc_ict__gpu_v100
##SBATCH --partition=gpu_v100
# On GPSC-C
##SBATCH --account=nrc_ict__gpu_a100
##SBATCH --partition=gpu_a100
##SBATCH --comment="image=nrc/nrc_all_default_ubuntu-22.04-amd64_latest"
##SBATCH --comment="image=registry.maze-c.collab.science.gc.ca/sschpcs/generic-job:ubuntu22.04_master"

#SBATCH --time=12:00:00
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=32
##SBATCH --gres=gpu:1
##SBATCH --gpus-per-task=1
#SBATCH --gpus-per-node=1
#SBATCH --mem=6G

# Append to the log file otherwise when your job gets requeued, you will lose your previous logs.
#SBATCH --open-mode=append
# log file will be named <job_name>-<job_id>.out
#SBATCH --output=%x-%j.out

# Tell SLURM you would like to requeue your job if not completed.
#SBATCH --requeue
# Ask SLURM to tell your code it is about to kill your job.
#SBATCH --signal=B:USR1@30

# Requeueing on Trixie
# [source](https://www.sherlock.stanford.edu/docs/user-guide/running-jobs/)
# [source](https://hpc-uit.readthedocs.io/en/latest/jobs/examples.html#how-to-recover-files-before-a-job-times-out)
function _requeue {
   echo "BASH - trapping signal 10 - requeueing $SLURM_JOB_ID"
   date
   # This would allow to generically requeue any job but since we are using XLM
   # which is slurm aware, XLM could save its model before requeueing.
   scontrol requeue "$SLURM_JOB_ID"
}

export TQDM_MININTERVAL=90

# This isn't strictly necessary if you have already source your tool stack.
source venv/bin/activate ""

function task {
  # put your commands here
}

# WARNING: You must send your task in the background in order for the requeueing mechanism to work.
task &
wait
```

### Shortest

If you don't want a wrapper script, we can always invoke `sbatch` with all its required arguments.

```sh
sbatch \
	--job-name=WMT25.eval \
	--partition=gpu_v100 \
	--account=nrc_ict__gpu_v100 \
	--time=12:00:00 \
	--nodes=1 \
	--ntasks-per-node=1 \
	--cpus-per-task=32 \
	--mem=6G \
	YOUR_COMMAND
```

### Using `utils.sh`

```sh title="utils.sh"
# Requeueing on Trixie
# [source](https://www.sherlock.stanford.edu/docs/user-guide/running-jobs/)
# [source](https://hpc-uit.readthedocs.io/en/latest/jobs/examples.html#how-to-recover-files-before-a-job-times-out)

function _requeue {
   echo "BASH - trapping signal 10 - requeueing $SLURM_JOB_ID" >&2
   date
   # This would allow to generically requeue any job but since we are using XLM
   # which is slurm aware, XLM could save its model before requeueing.
   scontrol requeue "$SLURM_JOB_ID"
}
export -f _requeue


function enable_automatic_requeueing {
  if [[ -n "$SLURM_JOB_ID" ]]; then
    echo "Enabling automatic requeueing." >&2
    trap _requeue USR1
  else
    echo "Impossible automatic requeueing." >&2
  fi
}


function enable_accounting_report {
  if [[ -n "$SLURM_JOB_ID" ]]; then
    echo "Enabling accounting report." >&2
    declare -a FORMAT_STRING=(
      JobID
      Submit
      Start
      End
      Elapsed
      ExitCode
      State
      CPUTime
      MaxRSS
      MaxVMSize
      MaxDiskRead
      MaxDiskWrite
      AllocCPUs
      AllocTRES%-50
      NodeList
      JobName%-30
      Comment%-80
    )
    SACCT_FORMAT=$(IFS=","; echo "${FORMAT_STRING[*]}")
    export SACCT_FORMAT
    trap "sacct --jobs $SLURM_JOB_ID --format=$SACCT_FORMAT" 0
    unset FORMAT_STRING
  else
    echo "Impossible accounting report." >&2
  fi
}


function git_diff {
  function differ {
    local -r remote_branch=$(git symbolic-ref refs/remotes/origin/HEAD)
    local -r local_branch=$(git branch --show-current)
    local -r common_branch=$(git merge-base $remote_branch $local_branch)

    echo "remote branch: $remote_branch"
    echo "local branch: $local_branch"
    echo "common branch: $common_branch"
    git remote -vv
    git status -b --porcelain=v2
    git --no-pager diff $common_branch $local_branch
  }

  while IFS=$'\t' read -r name location; do
    echo "$name"
    echo "$location"
    ( cd "$location" && differ | cat; )
  done < <(uv pip list --editable --format json | jq --compact-output --raw-output '.[] | [.name, .editable_project_location] | @tsv')
}


# Output debugging information
function debug_info {
  echo "DEBUGGING INFO" >&2

  {
    date
    hostname
    uname --all
    cat /etc/issue
    pwd
    command -v python
    # [How to list variables declared in script in bash?](https://stackoverflow.com/a/1305273)
    # In section SHELL BUILTIN COMMANDS (in the set section) it says: "In
    # posix mode, only shell variables are listed."
    ( set -o posix; set; )
    tr ":" "\n" <<< "$LD_LIBRARY_PATH"
    # What conda/uv environment are we in?
    # Record all package versions.
    if [[ -n "$VIRTUAL_ENV" ]]; then
      echo "VENV: $VIRTUAL_ENV"
      command -v uv
      uv pip list
      uv pip freeze
    fi
    if [[ -n "$CONDA_DEFAULT_ENV" ]]; then
      command -v conda
      conda env export
    fi
  } >&2

  {
    # [Troubleshooting NCCL issues](https://docs.axolotl.ai/docs/nccl.html)
    nvidia-smi nvlink --status

    nvidia-smi --query-gpu=compute_cap

    # What GPU id is assigned to this job.
    nvidia-smi --list-gpus
    nvidia-smi
  } | sed 's/^/   /' >&2

  git_diff

  echo "DEBUGGING INFO END"
  echo;echo;echo
}


function write_slurm_script {
  local -r _output_dir=${1:-.}
  local -r script_path="$_output_dir/$SLURM_JOB_NAME-$SLURM_JOB_ID.slurm"

  if [[ -n "$SLURM_JOB_ID" ]]; then
    mkdir -p "$_output_dir"
    scontrol write batch_script "$SLURM_JOB_ID" "$script_path"
    chmod a-w "$script_path"
    chmod ug+x "$script_path"
  fi
}


head -n 123123123 "${BASH_SOURCE[0]}" >&2

# Fix SLURM environment variables.
export SLURM_JOB_CPUS_PER_NODE=${SLURM_JOB_CPUS_PER_NODE%%(*)}   # '24(x2)' => '24'
export SLURM_JOB_CPUS_PER_NODE_PACK_GROUP_0=${SLURM_JOB_CPUS_PER_NODE_PACK_GROUP_0%%(*)}   # '24(x2)' => '24'
export SLURM_STEP_TASKS_PER_NODE=${SLURM_STEP_TASKS_PER_NODE%%(*)}   # '4(x2)' => '4'
export SLURM_TASKS_PER_NODE=${SLURM_TASKS_PER_NODE%%(*)}   # '4(x2)' => '4'

# NOTE: We set OMP_NUM_THREADS or else we get the following Warning:
# WARNING:torch.distributed.run:
# *****************************************
# Setting OMP_NUM_THREADS environment variable for each process to be 1 in
# default, to avoid your system being overloaded, please further tune the
# variable for optimal performance in your application as needed.
# *****************************************
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK:-$(nproc)}

# If reserved but unallocated memory is large try setting
# PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True to avoid fragmentation.
# See documentation for Memory Management
# (https://pytorch.org/docs/stable/notes/cuda.html#environment-variables)
#PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True


# These are required to setup the distributed framework.
export TQDM_MININTERVAL=90
head_node_ip=$(scontrol show hostnames "$SLURM_JOB_NODELIST" | head -n 1)
export head_node_ip
export head_node_port=$(( SLURM_JOB_ID % (50000 - 30000 + 1 ) + 30000 ))

# When running on the head-node for debugging
export SLURM_GPUS_ON_NODE=${SLURM_GPUS_ON_NODE:-0}
export SLURM_NNODES=${SLURM_NNODES:-1}
export SLURM_CPUS_PER_TASK=${SLURM_CPUS_PER_TASK:-4}
```

```sh title="script.slurm"
#!/bin/bash
# vim:syntax=bash:sw=2:ts=2

#SBATCH --job-name=TraLLN.lmf.sft
#SBATCH --comment="TraLLM: LLaMa-Factory sft"

# Find your accounts and partitions with the following commands:
# sacctmgr show user withassoc format=account,user,defaultaccount where user=$USER
# sinfo

# Synthia
#SBATCH --partition=SynthiaGPU-Preempt
#SBATCH --account=dt-base
# Trixie
##SBATCH --partition=TrixieMain,JobTesting
##SBATCH --account=dt-mtp
# On GPSC7
##SBATCH --partition=gpu_a100
##SBATCH --account=nrc_ict__gpu_a100
# On GPSC5
##SBATCH --partition=gpu_v100
##SBATCH --account=nrc_ict__gpu_v100
# On GPSC-C
##SBATCH --partition=gpu_a100
##SBATCH --account=nrc_ict__gpu_a100
##SBATCH --comment="image=nrc/nrc_all_default_ubuntu-22.04-amd64_latest"
##SBATCH --comment="image=registry.maze-c.collab.science.gc.ca/sschpcs/generic-job:ubuntu22.04_master"

#SBATCH --time=12:00:00
#SBATCH --nodes=1
#SBATCH --gpus-per-node=8
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=64
#SBATCH --mem=256G

# Append to the log file otherwise when your job gets requeued, you will lose your previous logs.
#SBATCH --open-mode=append
# log file will be named <job_name>-<job_id>.out
#SBATCH --output=%x-%j.out

# Tell SLURM you would like to requeue your job if not completed.
#SBATCH --requeue
# Ask SLURM to tell your code it is about to kill your job.
#SBATCH --signal=B:USR1@30

source utils.sh  # debug_info(), enable_automatic_requeueing() enable_accounting_report(), write_slurm_script()

enable_automatic_requeueing
enable_accounting_report

write_slurm_script

# GPSC
# [[ $JOBCTL_SLURM_CELLS =~ gpsc[^3] ]] && export https_proxy=http://webproxy.science.gc.ca:8888
# [[ $JOBCTL_SLURM_CELLS =~ gpsc[^3] ]] && export http_proxy=http://webproxy.science.gc.ca:8888
# GPSC-C
# [[ $JOBCTL_SLURM_CELLS =~ gpscc3 ]] && export https_proxy=http://webproxy.collab.science.gc.ca:8888
# [[ $JOBCTL_SLURM_CELLS =~ gpscc3 ]] && export http_proxy=http://webproxy.collab.science.gc.ca:8888

# If reserved but unallocated memory is large try setting
# PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True to avoid fragmentation.
# See documentation for Memory Management
# (https://pytorch.org/docs/stable/notes/cuda.html#environment-variables)
#PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

export LOGLEVEL=INFO
export NNODES=$SLURM_NNODES
export NPROC_PER_NODE=$SLURM_GPUS_PER_NODE
export HEAD_NODE_IP=$head_node_ip
export HEAD_NODE_PORT=$head_node_port
export NODE_RANK=$SLURM_NODEID
export NCCL_IB_DISABLE=0
# export NCCL_SOCKET_IFNAME=^lo,docker0
export NCCL_DEBUG=INFO
export TORCH_NCCL_BLOCKING_WAIT=1 # Ensure NCCL waits for operations to finish export NCCL_ASYNC_ERROR_HANDLING=1 # Allow handling of NCCL errors asynchronously

source venv/bin/activate ""
export HF_HOME=$HOME/scratch/cache/huggingface

function task {
  local -ar extra_args=("$@")

  accelerate launch \
    --multi_gpu \
    --num_processes="$SLURM_GPUS_ON_NODE" \
    --num_machines="$SLURM_NNODES" \
    --mixed_precision=bf16 \
    -m axolotl.cli.train \
      "$config" \
      --output-dir="$output_dir" \
      --dataloader-num-workers="$SLURM_CPUS_PER_TASK" \
      --dataset-num-proc="$SLURM_TASKS_PER_NODE" \
      --dataset-processes="$SLURM_TASKS_PER_NODE" \
      --deepspeed deepspeed_configs/zero1.json \
      ${extra_args[@]}
}


# Call this after you have setup your environment and all your local variables
debug_info

# WARNING: You must send your task in the background in order for the requeueing mechanism to work.
task "$@" &
wait
```
