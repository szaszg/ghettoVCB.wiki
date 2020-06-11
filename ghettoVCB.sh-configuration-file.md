### Configuration file

The configuration file is a shell script, so you have to follow some rule:
* the syntax of a line is VARIABLE_NAME=VALUE, there **is no** any space or tab between the variable name and the equal sign, and between the equal sign and the value
* if a value contain space or tab, you have to quote with double or single quote: VARIABLE_NAME="VALUE" or VARIABLE_NAME='VALUE'
* if a value contain shell specific character ($, \*, ?, \!, \|, &, ", ', etc) you have to escape or quote: VARIABLE_NAME=VALUE\\"VALUE or VARIABLE_NAME="VALUE|VALUE". You cannot quote $ * ? with double quote, you should use single quote (or escape with backslash): VARIABLE_NAME='*'
* if you want to set an empty value, you have to write: VARIABLE_NAME=
* You can add comments after a \#: \#This is a comment or VARIABLE_NAME=VALUE #this is an another comment

### The variables
    
    VM_BACKUP_VOLUME=/vmfs/volumes/mini-local-datastore-hdd/backups
    #directory that all VM backups should go (e.g. /vmfs/volumes/SAN_LUN1/mybackupdir)
    
    DISK_BACKUP_FORMAT=thin
    # Format of VMDK backup files
    # on non VMFS (e.g. an NFS) volume you can only use 2gbsparse and the thick (zeroed or eagerzeroed) format
    # Values:
    # zeroedthick
    # 2gbsparse
    # thin
    # eagerzeroedthick
    # sesparse

    VM_BACKUP_ROTATION_COUNT=3
    # Number of backups for a given VM before deleting the "oldest" one
    
    VM_BACKUP_DIR_NAMING_CONVENTION="$(date +%F_%H-%M-%S)"
    # Directory naming convention for backup rotations (please ensure there are no spaces!)
    # If set to "0", VMs will be rotated via an index, beginning at 0, ending at

    POWER_VM_DOWN_BEFORE_BACKUP=0
    # Shutdown guestOS prior to running backups and power them back on afterwards
    # This feature assumes VMware Tools are installed, else they will not power down and loop forever
    # 1=on, 0 =off
    # you can override this option on a .vmx file with ghettoVCB.powerOff option
    # Yes, True or 1 make VM shutdown, No, False, 0 not shutdown before backup that specific VM

    ENABLE_HARD_POWER_OFF=0
    # enable power off (like unplug the power cable)
    # 1 = on, 0 = off

    ITER_TO_WAIT_SHUTDOWN=3
    # if the above flag "ENABLE_HARD_POWER_OFF "is set to 1, then will look at this flag which is the # of iterations
    # the script will wait before executing a hard power off, this will be a multiple of 60seconds
    # (e.g) = 3, which means this will wait up to 180seconds (3min) before it just powers off the VM

    POWER_DOWN_TIMEOUT=5
    # Number of iterations the script will wait before giving up on powering down the VM and ignoring it for backup
    # this will be a multiple of 60 (e.g) = 5, which means this will wait up to 300secs (5min) before it gives up

    ENABLE_COMPRESSION=0
    # enable compression
    # 0 = off, 1 = on with tar + gzip, 2 = on compress .vmsn and .vmdk files only

    COMPRESSION_CMD_COPY='lzop -c %f >%d'
    # compression command for copy (.vmsn files). This command has to leave source and save
    # compressed to a directory
    # %f - source file, %d - destination directory you should not quote args, ghettoVCB take care

    COMPRESSION_CMD_FILE='lzop %f'
    # compression command for a file (.vmdk files). This has to remove source file and save compressed to the same dir
    # %f - source file you should not quote arg, ghettoVCB take care

    VMDK_TEMP_PATH=
    # save virtual disk files (.vmkd) with **vmkfstools** to an NFS volume and
    # compressing it here (1) is far slower, than save virtual disk files (.vmkd)
    # with **vmkfstools** to a VMFS volume and compress it from here to the NFS volume (2)
    # if VMDK_TEMP_PATH is empty ghettoVCB uses the method No.1 if not, uses method No.2
    
    VM_SNAPSHOT_MEMORY=0
    # Include VMs memory when taking snapshot
    
    VM_SNAPSHOT_QUIESCE=0
    # Quiesce VM when taking snapshot (requires VMware Tools to be installed)
    
    SNAPSHOT_TIMEOUT=15
    # default 15min timeout
    
    ALLOW_VMS_WITH_SNAPSHOTS_TO_BE_BACKEDUP=0
    # Allow VMs with snapshots to be backed up
    # 0 - no, ignore VMs with snapshots
    # 1 - this WILL CONSOLIDATE EXISTING SNAPSHOTS!
    # 2 - PRESERVE SNAPSOTS
    
    LIVE_VM_BACKUP=0
    # Create a second snapshot to restore VM in running state
    
    ##########################################################
    # NON-PERSISTENT NFS-BACKUP OPTIONS
    #
    
    ENABLE_NON_PERSISTENT_NFS=0
    # Mount NFS volume before backup
    # 1 = on, 0 = off
    
    UNMOUNT_NFS=0
    # umount NFS datastore after backup is complete
    # 1 = yes, 0 = no
    
    NFS_SERVER=172.51.0.192
    # IP Address of NFS Server
    
    NFS_VERSION=nfs
    # NFS Version (v3=nfs v4=nfsv41) - Only v3 is valid for 5.5
    # on 6.5 i had problems with v3 :(
    
    NFS_MOUNT=/upload
    # Path of exported folder residing on NFS Server (e.g. /some/mount/point )
    # this is the server side path!
    
    NFS_LOCAL_NAME=backup
    # Non-persistent NFS datastore name
    # this is the VMware side name and path
    # e.g.: backup make a volume path /vmfs/volumes/backup
    
    NFS_VM_BACKUP_DIR=mybackups
    # Name of backup directory for VMs residing on the NFS volume
    
    IGNORE_VMX_OPTIONS=0
    # ignore ghettoVCB.noBackup and ghettoVCB.excludeDisk options
    #   equivalent with -x command line switch
    
    VM_SHUTDOWN_ORDER=
    VM_STARTUP_ORDER=
    # Comma separated list of VM startup/shutdown ordering

    RSYNC_LINK=0
    # RSYNC LINK 1=yes, 0 = no

    ##########################################################
    # EMAIL CONFIGURATIONS
    #
    
    EMAIL_ALERT=0
    # Email Alerting 1=yes, 0=no

    EMAIL_LOG=0
    # Email log 1=yes, 0=no
    
    EMAIL_DELAY_INTERVAL=1
    # Email Delay Interval from NC (netcat) - default 1
    
    EMAIL_SERVER=auroa.primp-industries.com
    # Email SMTP server
    
    EMAIL_SERVER_PORT=25
    # Email SMTP server port
    
    EMAIL_USER_NAME=
    # Email SMTP username
    
    EMAIL_USER_PASSWORD=
    # Email SMTP password
    
    EMAIL_FROM=
    # e-mail address of the sender
    # you can use tokens: %%0, %%h, %%s and %%D similar to EMAIL_SUBJ
    
    EMAIL_STARTTLS
    # 0 - plain SMTP
    # 1 - use STARTTLS for mail sending
    
    EMAIL_AUTH
    # if empty - no authentication
    # plain - AUTH PLAIN
    # login - AUTH LOGIN
    
    EMAIL_TO=auroa@primp-industries.com
    # Comma separated list of receiving email addresses
    
    EMAIL_ERRORS_TO=
    # Comma separated list of additional receiving email addresses if status is not "OK"

    EMAIL_SUBJ='%%0 - %%h %%s'
    # template for e-mail subject
    # %%0 - replaced with base name of the script (ghettoVCB.sh)
    # %%h - replaced with hostname
    # %%s - replaced with short status (status text without "decoration")
    # %%S - replaced with long status text
    
    EMAIL_SUBJ_ERROR='%%0 - %%h %%s'
    # template for e-mail subject if status is not "OK"status is not "OK"
    
    ##########################################################
    # SLOW NAS CONFIGURATIONS - By Rapitharian
    ##########################################################
    #This Feature was added to the program to provide a fix for slow NAS devices similar to the Drobo and Synology devices. SMB and Home NAS devices.
    #This Feature enables the device to perform tasks (Deletes/data save for large files) and has the script wait for the NAS to catchup.
    #This code has been in production on the authors systems for the last 2 years.
    
    ENABLE_NFS_IO_HACK=0
    # Enable use of the NFS IO HACK for all NAS commands 1=yes, 0=no
    # 0 uses the script in it's original state.
    
    NFS_IO_HACK_LOOP_MAX=10
    # Set this value to determine how many times the script tries to work arround I/O errors each time the NAS slows down.
    # The script will skip past this loop if the NAS is responsive.
    
    NFS_IO_HACK_SLEEP_TIMER=60
    # This value determines the  number of seconds to sleep, when the NFS device is unresponsive.
    
    NFS_BACKUP_DELAY=0
    # ONLY USE THIS WITH EXTREMELY SLOW NAS DEVICES!
    # This is a Brute-force/Mandatory delay added on top of any delay imposed by the NFS_IO_Hack.
    # Set a delay timer to allow the NFS server to catch up to GhettoVCB's stream, when the NAS isn't responding timely.
    # This acts like a cooldown period for the NAS.
    # The value is measured in seconds.  This causes the script to pause between each VM.

