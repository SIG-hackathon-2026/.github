# Practical information

For this hackathon we're using the SURF Experimental Technologies Platform. This is a living doc, we will update this throughout the day.

There are extensive docs available from SURF (https://servicedesk.surf.nl/wiki/spaces/WIKI/pages/62226665/Experimental+Technologies+Platform).

## Running jobs

- ETP uses SLURM for job scheduling. Commands can be run using `srun`, scripts using `sbatch`. See https://servicedesk.surf.nl/wiki/spaces/WIKI/pages/96207409/Available+technologies#Availabletechnologies-Requestingresources for some ETP-specific information.
- There is an ARM node which breaks many commonly used tools. This node can be excluded by including `--exclude=j21n14` in your command.
