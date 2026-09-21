# Expanse

login.expanse.sdsc.edu

Refer to the [user guide](https://www.sdsc.edu/support/user_guides/expanse.html). Note the difference between queues, including shared queues. Don't ever do analyses that require running time profiling on shared queues. 

#### Misc commands
* To start interactive jobs, use something like: 
~~~ bash
srun --partition=debug --pty --nodes=1 --ntasks-per-node=2 -t 00:30:00 --wait=0 -A uot138 --export=ALL /bin/bash
~~~

or for longer ones:

~~~ bash
srun --partition=shared --pty --nodes=1 --ntasks-per-node=2 -t 03:00:00 --wait=0 -A uot138 --export=ALL /bin/bash
~~~

then, when the job starts, run
~~~bash
qstat -n
~~~
which shows you the node name (e.g., `comet-14-01`). Then simply ssh to that node. 

# Ranch

Good for long-term storage. 

ranch.tacc.utexas.edu

# CALAB

### Usage

CALAB is our private cluster with one login node (head node) and many CPU-only compute nodes (as of 04-10-2022). 

* Each compute node has 16 cores (up to 14 can be demanded by the user and 2 reserved for OS) and 
* 128 GB of RAM. 

The address is:

`ssh calab-fe.ucsd.edu`

For **file storage**, 
* use `/scratch00/`, `/scratch01/`, `/scratch03/` for most of your work. 
* Do NOT use `/mirarablab_data/<user_name>` directory. It's very slow now. Although this directory used to be a great choice for mid- to long-term data storage, it is now slow for IO-intensive jobs. 
* In compute nodes, you can use RAM (`/dev/shm`) as your scratch space. Beware that `/dev/shm` is not persistent.
* Use your home directory at  `/calab_data/mirarab/home/` just for code; it is not so great for long-term storage or for datasets. 

### Launching Jobs:

Do not run your jobs on the head node. CALAB uses SLURM job scheduler. This is an example bash job script that requests 1 CPU and runs two commands sequentially, `printf` and `sleep`:

~~~bash
#!/bin/bash
#SBATCH --job-name="TEST"
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH -o calab-jobs_out_%j
#SBATCH -e calab-jobs_err_%j
#SBATCH -t 48:00:00
#SBATCH -A miragrp

printf "Hello World!\n"
sleep 240
~~~

Save your script in a file (for example myscript.sh) and submit it as follows:

`sbatch myscript.sh`

You can monitor the status of your job using `squeue` command. For information about how to use SLURM job scheduler, please refer to online resources.

To get the entire node for 24 hours, use something like:

~~~bash
#!/bin/bash
#SBATCH --job-name="TEST"
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=14
#SBATCH -o calab-jobs_out_%j
#SBATCH -e calab-jobs_err_%j
#SBATCH -t 24:00:00
#SBATCH -A miragrp

printf "Hello World!\n"
sleep 240
~~~

### Interactive jobs:

To launch a shell on a compute node, run:
~~~bash
srun --pty --nodes=1 --ntasks-per-node=4 -t 00:12:00 -A miragrp --wait=0 /bin/bash
~~~

If you need to `ssh` to a compute node that you have a running job on, you can run `ssh n000`, where `n000` is the node's name.
To be able to directly login to a compute node from your local computer, use [ProxyJump](https://www.redhat.com/sysadmin/ssh-proxy-bastion-proxyjump) (assuming that you have a running job/session on that node). In particular, you can run a Jupyter Notebook on a compute node and use it with your browser by forwarding ports. First, run the below command on the login node of CALAB to launch a Jupyter Notebook on node `n000`:
~~~bash
srun --pty --nodes=1 -w n000 --cpus-per-task=14 --ntasks-per-node=1 -t 01:00:00 -A miragrp --wait=0 jupyter-lab --no-browser --port=2222 
~~~
Then locally, run the below `ssh` command to use your browser (`http://localhost:8888/`):
~~~bash
ssh asapci@n0000 -L 8888:localhost:2222 -J asapci@calab-fe.ucsd.edu    
~~~


## Note for all users:

Users can ssh into the computing nodes while they are running, and for this users should add their public rsa key to their own  ~/.ssh/authorized_keys file. 

# Setup ssh keys:

You would follow the instruction [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2) to setup passwordless ssh into servers. 

In order to generate a private and public key, you would use `ssh-keygen` command.

## ssh-keygen

~~~bash
ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/demo/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/demo/.ssh/id_rsa.
Your public key has been saved in /home/demo/.ssh/id_rsa.pub.
The key fingerprint is:
4a:dd:0a:c6:35:4e:3f:ed:27:38:8c:74:44:4d:93:67 demo@a
The key's randomart image is:
+--[ RSA 2048]----+
|          .oo.   |
|         .  o.E  |
|        + .  o   |
|     . = = .     |
|      = S = .    |
|     o + = +     |
|      . o + o .  |
|           . o   |
|                 |
+-----------------+
~~~