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


# TSCC

## Useful commands: 


### yqd

`yqd --user=<username>` to see why the job is waiting. If you want to check
who is using the queue at any point, you can simply grep for your home
queue name with

~~~
[esayyari@tscc-login2 ~] qstat |grep home-mirarab
~~~

### Example:

~~~
[esayyari@tscc-login2 ~] yqd --user=chaos
8619219 (chaos home-mirarab 1x16 [] 17:08:20): 0 nodes unreserved
8619220 (chaos home-mirarab 1x16 [] 17:07:18): 0 nodes unreserved
8628177[100] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
8628177[101] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
8628177[102] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
~~~

### lsjobs
To use the hotel, pdafm, and gpu-hotel nodes, you would submit a job via `qsub` with `-q hotel`, `-q pdafm`, or `-q gpu-hotel`, respectively. 

To check the status for each set of nodes, we could use the command `lsjobs` script, which is accessible to users, so you can survey node availability before deciding which queue will most likely get you the fastest response.
 
~~~bash
[esayyari@tscc-login2 ~] lsjobs --property=hotel-node | grep FREE
tscc-0-27: 4712549/serein/hotelx4 4712724[119]/jus022/hotelx2 4712724[125]/jus022/hotelx2 4712724[126]/jus022/hotelx2 FREEx6
tscc-0-32: 4682258/esticca/hotelx1 4682272/esticca/hotelx1 4712414/pedge/hotelx2 4712432/pedge/hotelx2 4712528/serein/hotelx4 4712724[115]/jus022/hotelx2 4712724[118]/jus022/hotelx2 4712794/cipres_test/hotelx1 FREEx1
tscc-0-62: 4656595/gpratt/hotelx8 4712724[127]/jus022/hotelx2 4712724[93]/jus022/hotelx2 4712724[94]/jus022/hotelx2 FREEx2

[esayyari@tscc-login2 ~] lsjobs --property=pdafm-node
tscc-4-0: 4712599/qiw034/pdafmx10 FREEx22
tscc-4-1: FREEx32

[esayyari@tscc-login2 ~] lsjobs --property=gpu-hotel-node
tscc-gpu-5-8: FREEx12
tscc-gpu-7-7: FREEx12
tscc-gpu-7-8: FREEx12
~~~
### timeleft

Another script, "timeleft", will tell you how much time remains on a job's requested walltime--an upper limit to the amount of time that it will continue to occupy a node.

~~~bash
[esayyari@tscc-login2 ~] timeleft tscc-3-[01]
35:09:28 4710623 tscc-3-0
45:34:08 4712658 tscc-3-1
~~~
### gbalance/gstatement

To show amounts of resources available on TSCC you would use the command gbalance or gstatement commands to check usage. gstatement provides more detailed information regarding the cluster resources usage.


~~~bash
[esayyari@tscc-login2 ~] gbalance -p mirarab-group

Id  Name          Amount Reserved Balance CreditLimit Available
--- ------------- ------ -------- ------- ----------- ---------
533 mirarab-group 160165        0  160165           0    160165
~~~

~~~bash
[esayyari@tscc-login2 ~] gstatement -p mirarab-group

################################################################################
#
# Statement for project mirarab-group
# Includes account 533 (mirarab-group)
# Generated on Fri Jul  7 16:24:04 2017.
# Reporting account activity from -infinity to now.
#
################################################################################

Beginning Balance:                    0
------------------ --------------------
Total Credits:                   816149
Total Debits:                   -655984
------------------ --------------------
Ending Balance:                  160165

############################### Credit Detail ##################################
Object  Action  JobId   Amount Time
------- ------- ------- ------ -------------------
Account Deposit         407865 2015-10-20 13:34:20
Job     Refund               1 2016-10-14 12:14:48
Job     Refund               1 2016-10-14 12:15:11


############################### Debit Detail ###################################

Object  Action   JobId         Project       User     Machine Amount  Time
------- -------- ------------- ------------- -------- ------- ------- -------------------
Job     Charge   3820815       mirarab-group esayyari TSCC         -1 2015-12-01 20:18:35
Job     Charge   3820823       mirarab-group esayyari TSCC         -1 2015-12-01 20:30:18
Job     Charge   3820825       mirarab-group esayyari TSCC         -1 2015-12-01 20:36:32
Job     Charge   3820827       mirarab-group esayyari TSCC         -1 2015-12-01 20:41:11
Job     Charge   3822304       mirarab-group esayyari TSCC         -1 2015-12-02 05:06:10
############################### End of Report ##################################
~~~


# Setup accounts for new users in CALAB:
This is only useful for the admin of the CALAB who has the root access to CALAB servers. To add accounts, use the following command:

~~~bash
sudo useradd -b /calab_data/mirarab/home/ -m -g GID_NUMBER -c "FIRST LAST" -s /bin/bash -u UID_NUMBER USERNAME
~~~

Where where GID_NUMBER is the appropriate value (e.g. group mirabab is 2000)
UID_NUMBER is in the appropriate range (e.g. users in mirabab would be in the 2000 - 2999 range)

To associate the user with the proper research group. Slurm sets things up like this for accounting purposes. 
~~~bash
sudo sacctmgr add user USERNAME Account=GROUP_ACCT
~~~

where GROUP_ACCT is: miragrp

Then set up a temporary password for the user using the command:

~~~bash
sudo passwd user
~~~

Finally, to setup things in CALAB for the new users so that they could submit jobs follow these steps:

There are two files in root's homedir - node_passwd and node_shadow (~root/node_passwd, and ~root/node_shadow)


1. Hand edit those two files, adding in the new lines created in /etc/shadow and /etc/passwd when new accounts are created. Be careful, do not add anything after the last entry - i.e. no extra characters, no extra lines.

2) Use a simple for loop to distribute the files to the nodes:

~~~bash
for i in `sudo cat ~root/.rhosts`; do 
     sudo scp ~root/node_passwd $i:/etc/passwd; 
     sudo scp ~root/node_shadow $i:/etc/shadow; 
done
~~~
This will update the nodes. However, to make it persistent on reboots:

3) Mount the VNFS
~~~bash
sudo perceus vnfs mount ubuntu_trusty_stateless_calab
~~~
4) Copy the files to the VNFS
~~~bash
sudo cp -p ~root/node_passwd /mnt/ubuntu_trusty_stateless_calab/etc/passwd
sudo cp -p ~root/node_shadow /mnt/ubuntu_trusty_stateless_calab/etc/shadow
~~~
5) Repackage the VNFS

sudo perceus vnfs umount ubuntu_trusty_stateless_calab

For pylauncher they should add their id_rsa.pub into authorized_keys
As well as changing their bashrc so that they use my mira_adm python path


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