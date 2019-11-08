Because Hercules is shared by many users in the research group its important to manage your Abaqus jobs appropriately. There is no load balancing or scheduling software in use currently, so talk with your fellow researchers about how many cores and the amount of time you need on Hercules.

## Check current jobs
To see if anyone else is running Abaqus jobs on Hercules currently, simply type `top` in an SSH terminal. In a column near the left you will see user names for running processes, and on the right you will see what the processes are named. Abaqus usually shows up in the latter column as `standard` and frequently has %CPU in excess of 100% (due to how the number is calculated). To quit top and return to the command prompt, type `q` at any time.

# Preparing files to submit
All Abaqus tasks for Hercules should be developed on your own computer locally. Prepare either a Python script or an Abaqus input file and transfer it to your scratch directory on Hercules.

## Running scripts
1. Open PuTTY and connect to Hercules.
2. Enter the following command to change to the scratch directory: `cd /scratch/username`
3. Enter the following command to run a script: `abaqus cae noGUI=scriptname.py`
4. Wait for script to run. It has completed when the prompt `[username@hercules ∼]$` appears in the command line again.

## Submitting jobs or UMATs
1. For a job: Enter the following command using the Shell Client command line: `abaqus cpus=1 -j jobname.inp`
* For a UMAT: Enter the following command using the Shell Client command line: `abaqus cpus=1 -j jobname.inp user=umat umatname`
**Note:** Do not increase the number of cores unless you understand the token system.
2. If prompted to do so, enter the path to the input file as follows: `/directory/username/jobname.inp`
**Note:** This will only occur if you didn’t change directory or you stored your file somewhere other than /scratch/username.
3. Open the network drive for /scratch/username in File Explorer.
4. Refresh the files displayed by pressing F5 until the lock file (extension .lck) has disappeared.
5. Copy the file named `jobname.odb` back to your computer to open in Abaqus CAE and view results.
6. Copy the files with extensions .log, .dat, and .msg back to your computer to view additional data.

