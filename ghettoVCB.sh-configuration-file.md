### Configuration file

The configuration file is a shell script, so you have to follow some rule:
* the syntax of a line is VARIABLE_NAME=VALUE, there **is no** any space or tab between the variable name and the equal sign, and between the equal sign and the value
* if a value contain space or tab, you have to quote with double or single quote: VARIABLE_NAME="VALUE" or VARIABLE_NAME='VALUE'
* if a value contain shell specific character ($, \*, ?, \!, \|, &, ", ', etc) you have to escape or quote: VARIABLE_NAME=VALUE\\"VALUE or VARIABLE_NAME="VALUE|VALUE". You cannot quote $ * ? with double quote, you should use single quote (or escape with backslash): VARIABLE_NAME='*'

     # directory that all VM backups should go (e.g. /vmfs/volumes/SAN_LUN1/mybackupdir)
     VM_BACKUP_VOLUME=/vmfs/volumes/mini-local-datastore-hdd/backups
    
     # Format output of VMDK backup
    # zeroedthick
    # 2gbsparse
    # thin
    # eagerzeroedthick
    DISK_BACKUP_FORMAT=thin

    # Number of backups for a given VM before deleting
    VM_BACKUP_ROTATION_COUNT=3
    
    # Directory naming convention for backup rotations (please ensure there are no spaces!)
    # If set to "0", VMs will be rotated via an index, beginning at 0, ending at
    VM_BACKUP_ROTATION_COUNT-1
    VM_BACKUP_DIR_NAMING_CONVENTION="$(date +%F_%H-%M-%S)"

    # Shutdown guestOS prior to running backups and power them back on afterwards
    # This feature assumes VMware Tools are installed, else they will not power down and loop forever
    # 1=on, 0 =off
    POWER_VM_DOWN_BEFORE_BACKUP=0

    # enable shutdown code 1=on, 0 = off
    ENABLE_HARD_POWER_OFF=0

    # if the above flag "ENABLE_HARD_POWER_OFF "is set to 1, then will look at this flag which is the # of iterations
    # the script will wait before executing a hard power off, this will be a multiple of 60seconds
    # (e.g) = 3, which means this will wait up to 180seconds (3min) before it just powers off the VM
    ITER_TO_WAIT_SHUTDOWN=3

    # Number of iterations the script will wait before giving up on powering down the VM and ignoring it for backup
    # this will be a multiple of 60 (e.g) = 5, which means this will wait up to 300secs (5min) before it gives up
    POWER_DOWN_TIMEOUT=5

    # enable compression with gzip+tar 1=on, 0=off, 2=compress .vmsn and vmdk files only
    ENABLE_COMPRESSION=0
    # compression command for copy (.vmsn files). This has to leave source and save compressed to a directory
    # %f - source file, %d - destination directory you should not quote args, ghettoVCB take care
    COMPRESSION_CMD_COPY='lzop -c %f >%d'
    # compression command for a file (.vmdk files). This has to remove source file and save compressed to the same dir
    # %f - source file you should not quote arg, ghettoVCB take care
    COMPRESSION_CMD_FILE='lzop %f'
    VMDK_TEMP_PATH=
    
    # Include VMs memory when taking snapshot
    VM_SNAPSHOT_MEMORY=0

