## This test is to test the behavior of 2 different nodeset (with different instance types) operate within the same partition or Job pack:

In the yaml file, we have two different nodesets and 3 different partitons: 


Once you created cluster

sinfo output will show all 3 different partitions:

```
PARTITION AVAIL  TIMELIMIT  NODES  STATE NODELIST
c2d1         up   infinite      3  idle% node2set-nodeset1-[0-2]
cmix         up   infinite      6  idle% node2set-nodeset1-[0-2],node2set-nodeset2-[0-2]
n2d1*        up   infinite      3  idle% node2set-nodeset2-[0-2]
```

WE have 3 different partitions
c2d1 = 3 nodes with c2d-standard-4 instances
n2d1 = 3 nodes with n2d-standard-4 instnaces
cmix = 6 nodes with 2 different notesets of c2d1 and n2d1

## Two different ways to submit jobs to all 6 nodes:

1. Using the Job Pack: 
```
srun -p c2d1 -N 3 hostname : -p n2d1 -N 3 hostname
```

2. Using the Partition:
```
srun -p cmix -N 6 --ntasks-per-node=1 hostname
```

Both commands came out with the same result:
```
node2set-nodeset1-0
node2set-nodeset1-1
node2set-nodeset1-2
node2set-nodeset2-1
node2set-nodeset2-0
node2set-nodeset2-2
```

