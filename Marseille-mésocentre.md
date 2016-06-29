Random tips for using oar and tools on Marseille mésocentre from the CIRM.

## Oar
* Oar usage: https://equipex-mesocentre.univ-amu.fr/oar/   
   
* List all nodes with their properties: `oarnodes`    
* List only node names: `oarnodes -l`

* Interactive job: `oarsub -I ...`
  * Example: `oarsub -I -l cpu=8,walltime=5:00:00 ./script.sh`  
* Batch: `oarsub -S ./mon_script.oar` (TODO: `chmod 755 ./mon_script.oar`)   
* List jobs for user: `oarstat -u <user>`   
* More descriptive list for user: `oarstat -u <user> -f`   
* Connect to the node on which the job runs: `oarsub -C <jobid>`   
* SSH to the nodes running a job: `OAR_JOB_ID=<jobid> oarsh <node>`   

### GPU Computing

* Allocate an interactive job on 1 node with 1 gpu: `oarsub -I -l host=1/gpunum=1 -p gpu`

### Visualisation
* Visu: https://equipex-mesocentre.univ-amu.fr/visu/
  * From the CIRM, you need to connect to the CIRM wifi to access to the visu nodes, not eduroam

Debug your running app:   
top, strace -p et gstack   

## Modules
To ensure that modules, especially Python modules, works correctly with cmake, check that the CMAKE_PREFIX_PATH is set in the module definition. Don't hesitate to re-create modules from the system if they seem to be missing the CMAKE_PREFIX_PATH.   
You can for example end up with detection error in cmake, with partial detection of a loaded Python module (e.g. Python/2.7.3) and partial detection of the system install python (2.6). This can cause errors like `_PyUnicodeUCS4_AsDefaultEncodedString`, where the two libraries have different encodings. 

Example:
Loading into a Python module: PYTHONHOME, PYTHONPATH, PATH is not enough to ensure correct detection from cmake (e.g. VTK cmake step)

## SSHFS on OS X:
Install:
* OS X Fuse and SSHFS: https://osxfuse.github.io/
* Install OS X Fuse with MacFuse Compatibility Layer (Important for GUI), and SSHFS
* Install Macfusion: http://macfusionapp.org/ and use a friendly GUI to mount with SSHFS