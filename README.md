# lepartitione
A lean, immediate, and accessible partition tool for formatting, mounting, and distributing virtual and physical drive systems.

# Core Instructionset

-> lep -dance # Lists all drive information
-> lep -fmt $(drive) $(format) # Formats a drive of choice with a desired format of choice
-> lep -ped $(drive) $(partition) # Mounts and edits a selected partition of choice
-> lep -dist $(drive) # Permanently mounts a drive of choice and automatically engraves it into the fdisk registry
-> lep -h # Shows a troughout help section for all 4 commands and their potential use cases