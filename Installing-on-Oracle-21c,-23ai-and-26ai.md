We uploaded to [GitHub](https://github.com/scotas/docker-images) an official script for installing Scotas OLS [2.0.5](https://github.com/scotas/docker-images/tree/master/ols-scripts-r6) (RDBMS 26ai)
The script requires Oracle 26ai Free full image built by Gerald Venzl.

```console
$ docker image ls|grep oracle
gvenzl/oracle-free:23.26.3-full                     24378d756aae       3.87GB             0B   U    
```

then checkout our scripts from GitHub using:

```console
$ git clone https://github.com/scotas/docker-images.git
Cloning into ‘docker-images’…
remote: Counting objects: 39, done.
remote: Compressing objects: 100% (28/28), done.
remote: Total 39 (delta 14), reused 32 (delta 10), pack-reused 0
Unpacking objects: 100% (39/39), done.
Checking connectivity… done.
$ cd docker-images
$ ./run-ols-r6.sh
```
**Important**: unlike Oracle Database Free for everyone image the script first run requires _**ORACLE_PWD**_ argument, it doesn’t work with random generated password. During this first startup your RDBMS will create all the datafiles at /opt/oracle/oradata container directory and unpack and install Scotas OLS, you will see some like this:
> OLS Installed OK….

> DATABASE IS READY TO USE!

If you work with Docker volumes check argument _-v "/home/data/db/26ai-ols:/opt/oracle/oradata"_ and adjust them to your installation.