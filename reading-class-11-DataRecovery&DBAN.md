# SSD Data Recovery Best Practices
1. Primary advantage of SSD overhard drive = nonvolatile memory chips that improve performance and loading speed
2. Less energy and more compact
3. Abscence of moving parts decreases the likelihood of damaging drive or disrupting data r/w in transit
4. Not infalliable despite advantages
5. Susceptible to memory deterioration and physical defaults
6. Flash memory wares out over time & capacitors PS, and controller chps prone to electical failures
7. This is why its necessary to avoid/prepare for data loss in advance of a potential failure

## How do I know if my SSD is failing?
1. Hard to detect
2. Common indicators
	a. Bad Blocks - storage segments corrupt due to memory or physical damage
	***Symptoms of Bad Blocks***
		***Saving, reading, writing results in failure; apps operate slowly or crash; prompts to repair the file system***
	b. File System Repair - could be connector port. Back up intergal files then proceed to repair the system
	c. Crashing - if crash after booting up but works noramlly after several reboots then SSD is probably failing. Run software to access the issue; reinstall OS after clearing data on the partition set. 
	d. Read-only mode - SSDs can cease function  except in read-only mode. If so, drive is most likely corrupt. Save important data before seeking a solution

## How do you fix a failed SSD?
RECOVERY OPTIONS INCLUDE:
1. Formatting the drive and redownloading the operating system
2. Power cycling the SSD - if corrupt through power failure this could be the solution. Unplug SATA leave power cable in. Leave power on for hald hour then turn if off for 30 seconds. Do it a second time. Turn power back on and reconnect SATA.
3. Idling in the boot menu - Similar to power cycling but Boot into BIOS for during half hour intervals and sit at the BIOS Screen
4. Updating SSD firmware - When firmware is bad can prevent r/w/x Run a firmware update tool. If firmware is corrupt it maybe irreparable
5. Updating Drivers - Device manager>DiskDrives>(rightclick) SSD to update

## Is it possible to recover data from a failed SSD?
1. Yes - the above solutions may prevent data loss
2. No - in worst case scenario, physical or firmware damage too extensive the drive may not be revived. Other cases corrupted drive may come back but data may be unsalvagable
3. TRIM- Advanced Technology Attachement (ATA) command helps OS know which data blocks it can clear. Expedites data recovery but also complicated data recovery
4. Achievable with the right tools: wizards, scans, specialized recovery services, and more expensive tools as well as tech experts specializing in data recovery

## SSD protection best practices
> Take precautions to catch and address SSD problems before they become full-blown failures
1. Download existing free software to monitor SSD health by traking temperature and  performance metrics
2. Many SSD come with  S.M.A.R.T.[Self-Monitoring, Analysis, and Reporting Technology] that warns of potential failures 
3. __Backup Strategy__ regularly and routinely

[Source: https://www.solarwindsmsp.com/blog/ssd-data-recovery-best-practices]



# How to Erase a Hard Drive Using DBAN
> free data destruction program used to completely erase all files on a hard drive
> Darik's Boot And Nuke (DBAN)

## How to Erase a Hard Drive
1. Download DBAN
2. Goal is to get the ISO file downloaded and then burned to a bootable device like a CD or flsh drive
3. Save the DBAN ISO file ~less then 20 MB 
3. Burn DBAN to disc or USB device: burn an ISO Image File to a DVD or Iso File to a USB Drive
4. Restart and Boot into DBAN disc or USB device - you will see it running...otherwise if normal boot takes place it is not working
5. Choose and option form DBAN main menu - keyboard only; no mouse operations. Function keys (F#)
	a. Can work in one of two ways
		1. enter a command to erase immediately
		2. choose hard drive to erase and select exactly how you want them deleted
		
		### DBAN Menu options
		1. f2 and f4 are informational
		2. f3 for quick operation as well as the autnuke	
		3. Enter key for interactive mode for more customization

6. Immediately start DBAN with a Quick Command (f3) - will _NOT_ ask you for which drives nor required to confirm any prompts 

DBAN COMMANDS AND DATA SANITIZATON METHOD
dod 
dodshort
ops2
gutmann
prng
quick
autonuke

***Follow data sanitzation method to learn how each tool will write over data***

7. Choose which hard drives to wipe with Interactive mode
	a. customize exactly how DBAN will erase and where
	b. J/K keys move you up and down on menu
	c. Enter will select an option
	d. P=PRNG settings with 2 options
	e. M=Method
	f. V=3 options for verification; recommend Verify Last Pass
	g. R=Rounds key
	h. Choose the drive. j/k up and down and use space to select/deselect
	i. F10 to begin wiping

8. Wait for DBAN to erase
9. Verify DBAN has successfully erased HD
10. Safely Remove disc or USB device and shutdown/restart computer

[Source:https://www.lifewire.com/how-to-erase-a-hard-drive-using-dban-2619148]
