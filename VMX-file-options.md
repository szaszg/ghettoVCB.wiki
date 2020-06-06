.vmx file options

You can add these options with Settings->VM Options->Advanced and "Edit configuration"

    ghettoVCB.noBackup = "Yes" -- do not backup this VM
        Yes, True, 1 - no backup
        No, False, 0 - backup
        If you start ghettoVCB.sh with -m "VMname" command line option, this option ignored
    
    ghettoVCB.excludeDisk = "scsi0:1 ide0:2" -- do not backup listed disks of this VM
        space separated list of "nodes" snapshot disk files ignored too
        maybe side effects if the disk "structure" is changed after a snapshot taken
    
    ghettoVCB.powerOff = "True" -- override global "power off before backup" option for this VM
        No, False, 0 - does not shutdown before backup
        Yes, True, 1 - shutdown before backup
    
    ghettoVCB.enableCompression = "scsi0:1 ide0:2" -- override global "enable compression" option
        No, False, 0 - does not compress this VM
        Yes, True, 1 - compress this VM (tar+gzip)
        space separated list of disk nodes and/or "vmsn" - compress only this disks and snapshot memory files

If you start ghettoVCB.sh with -x command line option, all of this options ignored.    