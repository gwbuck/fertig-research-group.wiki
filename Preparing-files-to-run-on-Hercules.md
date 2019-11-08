Because Hercules is shared by many users in the research group its important to manage your Abaqus jobs appropriately. There is no load balancing or scheduling software in use currently, so talk with your fellow researchers about how many cores and the amount of time you need on Hercules.

## Check current jobs
To see if anyone else is running Abaqus jobs on Hercules currently, simply type `top` in an SSH terminal. In a column near the left you will see user names for running processes, and on the right you will see what the processes are named. Abaqus usually shows up in the latter column as `standard` and frequently has %CPU in excess of 100% (due to how the number is calculated). To quit top and return to the command prompt, type `q` at any time.

# Preparing files to submit