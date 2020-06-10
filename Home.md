### Welcome to the **ghettoVCB-live** wiki!

This is a heavily modified version of the original **ghettoVCB** and **ghettoVCB-restore**.

#### ghettoVCB.sh -- backup VMs
New features:
* Backup with snapshots preserved
* "Live" backup - restore VM to running state
* File level compression of backup (the esx(i) gzip compression extremely slow)
* support e-mail servers with starttls
* customizable e-mail subject
* Overrides global settings with settings in .vmx file (Settings->VM Options->Advanced, Edit configuration)

[Configuration file](https://github.com/szaszg/ghettoVCB/wiki/ghettoVCB.sh-configuration-file)

#### ghettoVCB-restore.sh -- restore VMs
New features:
* "Interactive" restore mode - an aided restore process is far better
