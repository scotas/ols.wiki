We uploaded to [GiyHub](https://github.com/scotas/docker-images) two official Docker build image scripts for Scotas [2.0.1](https://github.com/scotas/docker-images/tree/master/ols-12cr1) (RDBMS 12c R1) and [2.0.2](https://github.com/scotas/docker-images/tree/master/ols-12cr2) (RDBMS 12c R2).

Both scripts are based on [Oracle Database Docker Image build scripts](http://whttps://github.com/oracle/docker-images/blob/master/OracleDatabase/README.md), and they make the installation of Oracle/Scotas OLS too easy.

It basically start by using your own Oracle 12c Docker image and install OLS’s binaries and license. Follow these steps to get your OLS up and running on Linux/Mac/Windows:

First check that you have the 12c image ready, for example:

`[mochoa@localhost ols-12cr2]$ docker image ls|grep oracle
oracle/database                12.2.0.1-ee                 1a870e15682d                6 weeks ago            14.8 GB
….`

then checkout our scripts from GitHub using:

`[mochoa@localhost tmp]$ git clone https://github.com/scotas/docker-images.git`
`Cloning into ‘docker-images’…`
`remote: Counting objects: 39, done.`
`remote: Compressing objects: 100% (28/28), done.`
`remote: Total 39 (delta 14), reused 32 (delta 10), pack-reused 0`
`Unpacking objects: 100% (39/39), done.`
`Checking connectivity… done.`
`[mochoa@localhost tmp]$ cd docker-images/ols-12cr2/`
`[mochoa@localhost ols-12cr2]$ ./buildDockerImage.sh`

.. Docker build steps here (requires internet connection)..

once you have Scotas OLS image ready at your local Docker images repository you can install OLS at first startup of your Docker container using:

`docker run –name <container name> \`
`-p <host port>:1521 -p <host port>:5500 \`
`-e ORACLE_SID=<your SID> \`
`-e ORACLE_PDB=<your PDB name> \`
`-e ORACLE_PWD=<your database passwords> \`
`-e ORACLE_CHARACTERSET=<your character set> \`
`-v [<host mount point>:]/opt/oracle/oradata \`
`ols-official:2.0.2`

> Important: unlike Oracle official Docker image script first run requires ORACLE_PWD argument, it doesn’t work with random generated password. During this first startup your RDBMS will create all the datafiles at <host mount point> directory and unpack and install Scotas OLS, you will see some like [this](https://github.com/scotas/docker-images/blob/master/ols-12cr2/run-ols.sh):

ODCI patched
Installing OLS…
OLS installed see /home/oracle/install-OLS.log and /home/oracle/install-OLS.err files for details
OLS Installed OK….
#########################
DATABASE IS READY TO USE!
#########################

after a successful Database creation you can start/stop the container, rm and run again without the ORACLE_PWD argument.

Note: that the CDB and PDB$SEED are patched against an update version of ODCI.jar library, the included library for RDBMS 12c R1 and R2 are outdated and doesn’t have a correct wrapper files for latest ODCI library, see this [post](http://marceloochoa.blogspot.com.ar/2014/11/upgrading-systems-libraryclasses-on-12c.html?q=ODCI) for more details.

Note: During first startup you will see an ora_m00n_pid process consuming a lot of CPU, this is because once you start using Java inside the Database a [JIT](https://docs.oracle.com/database/122/JJDEV/Oracle-JVM-JIT.htm#JJDEV13306) compilation phase start converting Java code to assembler, it includes a complete Java/Oracle stack and Scotas OLS code, after a week of OLS usage all Java code must be compiled to assembler and this process only takes some CPU usage, obviously when all the code is compiled your indexing and query time will be faster.