**1. Generating LBR brstack script in Windows using SEP**

Windows does not have a tool like perf in Linux, but Intel VTune has a tool called SEP with a functionality similar to perf record and perf script in Linux, although this functionality is limited only to brstack using LBR.  
The implementation of this functionality will be different based on the VTune version.

First, download Intel OneAPI tool or VTune. If you have no concerns for the disk space, we recommended to install Intel One API tool, which includes all of Intel tools including Intel ICX compiler:  
https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html

If you have limited disk space, you can install only VTune from here:  
https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler-download.html


If VTune version is 2024.0, use this sep command:
```
$sep.exe -start -out app.tb7 -ec BR_INST_RETIRED.NEAR_TAKEN:PRECISE=YES:SA=400009:pdir:lbr:USR=YES -lbr no_filter:usr -perf-script ip,brstack -app app.exe -args "options"
```

If the OneAPI tool or VTune version is 2024.1, there is a newer option called -atype:  
Check the capability of SEP for this option with the command below:  
`$ sep -atypelist`  
The output of -atypelist should be like below. If you see hwpgo in the list, then you can run the later command, otherwise use the sep command above used for the 2024.0 version.  
```
$sep -atypelist
Atype: hotspots
Atype: uarch-exploration
Atype: memory-access
Atype: io
Atype: hwpgo
```
```
$sep -start -out app.tb7 -atype hwpgo -lbr no_filter:usr -perf-script event,ip,brstack -app app.exe -args "options"
```

The output file from both sep commands is app.perf.data.script.  

**2. Generating perf script output like file**

First, you'll need to clone this repository <add Yeongseon's repository here>, the main script is gen_brstackinsn.py.  
To run gen_brstackinsn.py, you need the app.perf.data.script file from the previous step, app.exe, and its pdb file ready. If app.exe calls another dll file which does most of jobs, use the dll file instead of app.exe. both files used should be in the same directory.  
```
$python gen_brstackinsn.py -i full_path\app.perf.data.script -a full_path\app.exe [or full_path\app.dll]
```

The output file is app.exe-c4000009.perf.script, a perf script output like file that perf-tools will use.  
4000009 is sample after value (SAV), and this value is fixed at 400009 in sep.exe in VTune 2024.1, but VTune 2024.0 allows to change it. However, app.perf.data.script is created with a different SAV, you can add an option, -sav=value.

**3. Processing using do.py**

Run do.py on the .perf.script file using the process-win command:
```
./do.py process-win -w app.exe-c4000009.perf.script
```
This command will run the LBR-profile step processing the samples from the input file and generate all the related output files, mainly .info.log.  