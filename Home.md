# Project Assignment Part 2 Documentation

### Architecture

#### Cowboy Architecture:
* **252 standard compute nodes each of:** dual intel Xeon E5-2620 Sandy Bridge hex core 2.0 GHz w/32GB of 1333 MHz RAM

* **2 “fat" nodes each of:** 256 GB RAM and an NVIDIA Tesla C2075 card

#### Targeted model architecture:

When we originally started, we believed the best type of nodes to use for our compute and head nodes were the C6220 Nodes on the APT Cluster to match the number of processors/cores from cowboy and to stay reasonably close in terms of memory. In addition we wanted to use a C4130 from the Clemson Cluster as our model "fat" node for its 	
two Tesla K40m GPUs.

Citation: https://hpcc.okstate.edu/learn-about-cowboy#overlay-context=

#### Actual model architecture:

##### Topology

![An image of the cluster topology we are using](https://github.com/ggettin/3620Project/blob/master/topology.png)

As shown in the image above, we have selected to use six nodes: 3 compute nodes (compute-1, compute-2, compute-3), 1 home directory node (home), 1 fat node (fat), and 1 scratch node (scratch). 

The compute nodes are all of node type C6320 from the Clemson CloudLab site and are imaged with disk image of Centos 7.1.
use: http://docs.cloudlab.us/hardware.html
* **5 standard compute nodes each of:** dual Intel E5-2683 v3 14-core CPUs at 2.00 GHz (Haswell) w/256GB ECC Memory

* **1 “fat" nodes each of:** 256GB ECC Memory, it is a another c6320 node


### Scripts:

#### initiate.sh:

Our very first setup script to be run, initiate.sh, is saved on to our Palmetto home directories, and is ran from Palmetto. What initiate.sh does is ssh into each node of our model and clones our git repository, gives permissions for the setup scripts to be ran, and then runs them in the correct order. The scripts that are run on the individual nodes are in the following order can be described as:

#### headfirst.sh:

headfirst.sh is the first script to be run on the head node. It’s primary job is to export the /opt, /home, and /var/nfs directories to be shared by all nodes. It does this by writing the internal IP addresses of all other nodes to it’s /etc/exports file with each directory it will be exporting and the permissions each node has with the given directory.

#### scratch.sh:

scratch.sh’s has a few responsibilities. Its first task is to export a /scratch directory to be shared by all the other nodes. This is done in the same way that headfirst.sh writes the directories it is responsible for to its /etc/exports. Next is to mount the three directories shared by the head node. After doing its jobs for setting up the NFS, it begins preparing to be a torque client node by ensuring its /etc/hosts file matches with the other nodes in the mode.

#### compute1.sh, compute2.sh, compute3.sh, and fat.sh:

The next setup scripts to be run after scratch.sh are compute1.sh, compute2.sh, compute3.sh, and fat.sh. These scripts install gcc for c and c++ on each respective node. Next, it sets up the directories /var/nfs/ and /scratch/ to be used as nfs clients for the head and scratch nodes respectively. It then mounts the nfs directories with their respective IPs (the head node for /home/, /opt/, and /var/nfs and the scratch node for /scratch/). Lastly, it puts the host names of all known hosts (head, compute-1, compute-2, compute-3, fat, and scratch) into the /etc/hosts/ directory.

#### headsecond.sh:

The second script to be run from the head node alone is the script, headsecond.sh. This initially sets up head to be a client node for the server node, scratch, and simultaneously mounts the scratch node IP to the list of host names. Next, it unzips the gtrace information in the job_events folder and copies it into the asg4 folder. From here it installs gcc and git and then clones the torque repository, unpacks it, then installs it. After this it adds all host names to the /etc/hosts/ directory as well as their respective IPs. From this point the focus changes to setting up torque on each node by using scp, ssh, and sshpass to run commands on all the other nodes and setting them up as torque clients.

#### all.sh

Our last script we run is all.sh and it's run from every single node simultaneously. It downloads compressed files for modules, tk8, and then unzips them. From there it edits the file /usr/local/Modules/3.2.10/init/.modulespath by making the modules file point to our /opt/ version of the modules. Next, it changes /etc/profile.d/modules.sh to be compatible with the module files that we setup. Next it downloads and unzips tar files for gmp, mpfr, mpc, gcc, and mpi. Lastly, it puts everything from /Project/ourmodulefiles/ into /opt/modulefiles/