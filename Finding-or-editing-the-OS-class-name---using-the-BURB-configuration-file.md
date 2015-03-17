So I have come to a problem. My `ubuntu 14.10`, `ubuntu studio` and `bodhi linux` all have the class name `ubuntu`. So I need to change these. 
##Step 1 - edit BURG configuration
The [BURG configuration file](https://code.google.com/p/burg/wiki/ConfigurationVariables) is the place to look:
```
$ sudo pico /etc/default/burg
```

Here we set the parameters and each one is listed very nicely [here](https://code.google.com/p/burg/wiki/ConfigurationVariables). If BURG was written correctly then these paramaters will survie updates. At the of the file I entered the following:
```bash
# daithi coombes - override os class names for linking with custom icons
GRUB_CLASS_OVERRIDE="/dev/sda11=bodhi:/dev/sda5=studio"
```

The format of the above is:
```
GRUB_CLASS_OVERRIDE="{partition}={name}:{partition2}={name2}:{partition3}={name3}"
```
if only editing one class name you can leave out the `:`
```
GRUB_CLASS_OVERRIDE="{partition}={name}"
```

#### Note:
If you need to find the paths for each your partitions then its `blkid` to the rescue:
```bash
$ sudo blkid 
[sudo] password for daithi: 
/dev/sda2: PARTUUID="a19d0b9e-20f6-44c2-954d-d94c4914e72f" 
/dev/sda3: PARTLABEL="Microsoft reserved partition" PARTUUID="93b7e..."
/dev/sda4: LABEL="Win 8.1" UUID="36A6..." TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="6e401..." 
/dev/sda5: LABEL="Ubuntu Studio" UUID="8a773..." TYPE="ext4" PARTUUID="ee4fb4..." 
/dev/sda6: LABEL="DATA" UUID="F6F8E..." TYPE="ntfs" PARTLABEL="Basic data partition" PARTUUID="1da51..." 
/dev/sda7: LABEL="Ubuntu 14.10" UUID="2470c..." TYPE="ext4" PARTUUID="2c4ab..." 
/dev/sda8: UUID="4532a..." TYPE="swap" PARTUUID="61854..." 
/dev/sda9: LABEL="Kali" UUID="4c697..." TYPE="ext4" PARTLABEL="Kali 1.1.0" PARTUUID="84126..." 
/dev/sda10: LABEL="Fedora_21" UUID="a0804..." TYPE="ext4" PARTUUID="71af1..." 
/dev/sda11: UUID="febed7..." TYPE="ext4" PARTUUID="6329c..." 
/dev/sda12: UUID="2015-..." LABEL="TAILS 1.3 - 20150223" TYPE="iso9660" PTUUID="7c2557c3" PTTYPE="dos" PARTUUID="eaee07..." 
```


##Step 2 - update BURG
now update burg
```
$ sudo update-burg
```
