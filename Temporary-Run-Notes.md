## A place to keep notes that need to find their way in to playbooks shortly 

(But we don't have time to write the full playbooks yet). 

## ECS Cluster -> Tasks -> Checkbox for any particular task -> Stop

This will cause it to stop, which will trigger the cluster manager to re-start a new instance.  You *can* stop all instances of a particular type of container, but that will disrupt the service while the new instances spawn (about five minutes on the staging cluster).  