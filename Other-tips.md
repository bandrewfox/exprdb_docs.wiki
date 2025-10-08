# Tips and Notes page

This page will have a collection of notes and tips that I don't want to lose.

## AWS

### Mount a new volume

These instructions are a couple years old and need updating

    sudo file -s /dev/sdf   # [get the real dev name not the symbolic link]
    sudo file -s /dev/nvme3n1     # [make sure this returns "data" not listing filesytem info]
    sudo mkfs -t ext4 /dev/nmve3n1  # [this is destructive - use a newer fs type]
    sudo mkdir /mnt/site1
    sudo lsblk
    sudo mount /dev/sdf /mnt/site1
    # or, if your mounting a volume which used to run as a boot device, pick the partition as /dev/sdj1
    cat /etc/mtab
    grep site /etc/mtab
    sudo sh -c 'grep site1 /etc/mtab >> /etc/fstab'
    cat /etc/fstab


## Installing Gemini CLI

Some [helpful docs](https://github.com/google-gemini/gemini-cli).

    # go to NVM to get the latest version for the command and then install
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

    # figure out the latest version of nodejs
    nvm install 24
    nvm use 24

    # run gemini CLI
    npx https://github.com/google-gemini/gemini-cli


