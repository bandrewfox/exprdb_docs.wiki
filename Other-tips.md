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

### to increase the size of the volume:

* make a snapshot in ec2 console
* increase volume size in ec2 console
* lsblk to confirm the volume is larger than 'df -h' says
* sudo resize2fs /dev/nvme5n1

## Build a new site:

* Create a volume on AWS console and attach it, then follow above instructions to mount it
* Follow instructions #1 below, be sure to edit the .env file and give a unique set of ports for each set of containers running on this instance.
* On AWS Route53, add a new A record for the new subdomain
* Edit `/mnt/revproxy/code/production_nginx/nginx-prod.conf` to add a new section, be sure to update the port
* Get a new subdomain certificate using instructions #2

Here are the instructions #1:

    sudo chown ec2-user:ec2-user /mnt/site1
    cd /mnt/site1/exprdb
    git clone exprdb
    cp exprdb/conf/docker/template.env .env
    cd /mnt/site1
    ln -s exprdb/.env .env
    vi .env
    docker compose -f docker-compose-env.yml up --build

And instructions #2:

    cd /mnt/revproxy/code
    ./list_certificates.sh
    ./update_cert.sh --base-domain needlegenomics.com --domains "site1 site2 site2" --email my@email.com

    # to renew cert every 90 days
    ./renew.sh

## run tests

`docker exec dev_djangoapp_1 python manage.py test feature_api`


## Installing Gemini CLI

Some [helpful docs](https://github.com/google-gemini/gemini-cli).

    # go to NVM to get the latest version for the command and then install
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

    # figure out the latest version of nodejs
    nvm install 24
    nvm use 24

    # run gemini CLI
    npx https://github.com/google-gemini/gemini-cli


