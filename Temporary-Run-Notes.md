## A place to keep notes that need to find their way in to playbooks shortly 

(But we don't have time to write the full playbooks yet). 

## ECS Cluster -> Tasks -> Checkbox for any particular task -> Stop

This will cause it to stop, which will trigger the cluster manager to re-start a new instance.  You *can* stop all instances of a particular type of container, but that will disrupt the service while the new instances spawn (about five minutes on the staging cluster).  

## Pipeline buildspec files

AWS Code Pipeline has two options to manage buildspecs, `Use a buildspec file`, which uses a `.yaml` from the repo  and `Insert build commands`, which is an in-console editor.  We are using `Insert build commands` and, until today, I incorrectly thought these had been created manually.  It turns out they are using TerraForm to push the `buildspec.yml` template from the repo into the `Insert build commands` option. We realised this when some TF commands unexpectedly overwrote information on staging that had been manually edited. 

This isn't clearly documented anywhere else that I can find, but has caused us continual problems for the last few weeks, so it needs to be. Either that, or it needs to be refactored away from this 'worst of both worlds' approach. 