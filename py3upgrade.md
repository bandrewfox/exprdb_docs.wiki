# Steps for upgrading py2 to py3 #


Go to your main directory where you run docker-compose:
```bash
cd /mnt/demo
```

Copy your existing codebase to a new location (in case you want to swap back)
```bash
mv exprdb exprdb_py2
```

Clone the py3 version
```bash
git clone git@github.com:bandrewfox/exprdb.git
```

Create a hard link from your existing .env config file to the exprdb code directory. We are making a hard link rather than a symlink because it needs to get copied to the django container, and it needs to be identical to the one in the docker-compose directory. The py3 version of the app reads env variables from this file for configuring the app. This file also needs to be in the same directory as docker-compose, since the env variables are used there. We could have a symlink from the parent directory to the exprdb code directory, but I'm worried that if you do 'git clone' or some sort of git reset, then the .env file could be totally lost. You should backup this .env file somewhere else since it has important information in it. Also don't share it or commit to a repo since it has passwords for accessing the database and the app admin.
```bash
ln .env exprdb/.env
```

Add this line (with your own random chars) to exprdb/.env
```bash
echo "CURRENT_SECRET_KEY=lkngdf98s6df6889f98d6f89623hkjdhjfwj34k" >> exprdb/.env
```

Confirm that your docker-compose-env.yml is a soft link to exprdb/conf/docker/docker-compose-env.yml
```bash
ls -l docker-compose-env.yml
```

Script files need to be unix mode (LF) text files, otherwise the entrypoint.sh file will not run, and then your django container will fail to start. Use this command to confirm if these files have LF and not CRLF (it will say "with CRLF line terminators" if it is CRLF, but it will not say anything about that if it is LF):
```bash
file exprdb/conf/docker/*.sh
file exprdb/conf/docker/flask/*.py
```

I solved some prior problems that I had with CRLF vs LF and developing in mixed windows/linux environments by using the .gitattributes file. If the above command 'file' shows CRLF line endings, then you need to do this:
```bash
# dos2unix exprdb/conf/docker/*
# dos2unix exprdb/conf/docker/flask/*
```

Restart docker containers using compose
```bash
docker-compose -f docker-compose-env.yml down
docker-compose -f docker-compose-env.yml up --build
```

If you need to go back to the python2 version:
```bash
mv exprdb exprdb_py3
mv exprdb_py2 exprdb
docker-compose -f docker-compose-env.yml down
docker-compose -f docker-compose-env.yml up --build
```