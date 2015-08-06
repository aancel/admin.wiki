Random tips for using oar and tools on Marseille mésocentre.

* Oar usage:
https://equipex-mesocentre.univ-amu.fr/oar/   
   
* Interactive job: 
```
oarsub -I ...
```   
* Batch: 
```
oarsub -S ./mon_script.oar
```    
(TODO: `chmod 755 ./mon_script.oar`)   
* List jobs for user: 
```
oarstat -u <user>
```   
* More descriptive list for user: 
```
oarstat -u <user> -f
```   
* Connect to the node on which the job runs: 
```
oarsub -C <jobid>
```   
* SSH to the nodes running a job: 
```
OAR_JOB_ID=<jobid> oarsh <node>
```   

Debug your running app:   
top, strace -p et gstack   