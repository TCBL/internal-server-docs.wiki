# TCBL User Data Manager: deploy & run on the production server

This procedure can be used on any (physical) server.
The documentation below uses example values (server name, domain, IP-address, URLs, UIDs, ...)
applicable for the [production server](server-info).
Change as needed. 


## Prerequisites

### 1. Build the latest stable version

Do this on some development machine (your laptop for instance).

Clone the latest version (or `pull` your installed version, if any):

```bash
$ git clone ssh://git@github.com/TCBL/tcbl-user-data-manager.git
```

Now see what the latest version is:
```bash
$ git tag
v1.0.0
v1.0.1
...
```

We will use version x.y.z throughout this guide, but of course substitute this with the appropriate version.

Check it out:
```bash
$ git checkout vx.y.z
```
Note that you are now in 'detached HEAD' state. This just means that any commits you make
will be lost, but this is what we want (unless for bugfixing maybe).

Now build and configure (since you know the production server) as described on the
[User Data Manager project page](https://github.com/TCBL/tcbl-user-data-manager).
If there is already a configuration and / or jks file on the server from a previous version, there is
probably no need to do this again, you can re-use the existing configuration / key store.

You should end up with 5 files:
* `UserDataManager-x.y.z-RELEASE.jar`
* `application.yml`: configuration file
* `scim-rp.jks` (or other filename, according to application.yml contents): file holding the SCIM key
* `services.json` (or other filename, according to application.yml contents): service definitions file
* `mailchimp.properties`: MailChimp configuration file

### 2. Java 8

The User Data Manager is written in the fantastic Java language and requires a JRE 8+ to run.
If not present on the production server, install (as root) with

```bash
apt install default-jre
```

### 3. The tw user

This user is created to run TCBL applications, and should be present on the system if
the instructions in [Server installation](server-installation) are followed.

### 4. The reverse proxy

In order to serve the User Data Manager through HTTPS port 443 on the same physical server running Gluu,
the Apache server *inside* the Gluu server needs to be set up to act as reverse proxy for it,
as described in [Gluu 3.0.x installation](gluu-3-0-x-installation).

### 5. Prepare a systemd tcbl-usermanager.service

Main documentation sources:

* <https://www.freedesktop.org/software/systemd/man/systemd.unit.html>
* <https://www.freedesktop.org/software/systemd/man/systemd.service.html>
* <https://www.freedesktop.org/software/systemd/man/systemd.exec.html>
* <https://docs.spring.io/spring-boot/docs/current/reference/html/deployment-install.html#deployment-install>

Note that we did not choose to make a fully executable jar as suggested in the last link,
because for systemd the embedded script is overkill, except for the cd to the working directory,
which is easily done with systemd's `WorkingDirectory` directive. 

Login on the server, become root user and make a new systemd unit `/etc/systemd/system/tcbl-usermanager.service`. Contents:
```
[Unit]
Description=a selfmade service to run the TCBL usermanager java application
Requires=fix-gluu.service mysql.service
After=fix-gluu.service mysql.service

[Service]
Type=simple
StandardOutput=null
User=tw
WorkingDirectory=/srv/opt/usermanager
ExecStart=/usr/bin/java -jar /srv/opt/usermanager/UserDataManager-current.jar
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```
Note 1: the dependency on `fix-gluu.service` (in 2 lines) should be removed if Gluu is not running on this server.

Note 2: Java returns exit code `143` when receiving the SIGTERM signal.

**Continue here as soon as a first deployment is available for testing.**

Test the service:
```
# systemctl start tcbl-usermanager.service
# systemctl status tcbl-usermanager.service
```

This should result in something similar to:
```
● tcbl-usermanager.service - a selfmade service to run the TCBL usermanager java application
   Loaded: loaded (/etc/systemd/system/tcbl-usermanager.service; enabled; vendor preset: enabled)
   Active: active (running) since Thu 2018-03-22 11:34:47 CET; 2h 22min ago
 Main PID: 4967 (java)
    Tasks: 46
   Memory: 694.8M
      CPU: 27.815s
   CGroup: /system.slice/tcbl-usermanager.service
           └─4967 /usr/bin/java -jar /srv/opt/usermanager/UserDataManager-current.jar

Mar 22 11:34:47 tcblsso2.ilabt.imec.be systemd[1]: Started a selfmade service to run the TCBL usermanager java application.
```

Finally, enable this service to start at system reboot:
```
# systemctl enable tcbl-usermanager.service
```

Reboot, become root again and execute (repeatedly if needed):
```
# journalctl -xe
```

In the output, verify that the `tcbl-usermanager.service` started up.
If Gluu is running on the same server, also verify that the `fix-gluu.service` started up before it.

Verify that the TCBL usermanager is online and that login works...   

## Deployment

Before the first deployment, create the necessary directory on the server:
```bash
# cd /srv/opt
# mkdir usermanager
# chmod 775 usermanager
# chown tw:tcbl usermanager
```

Deploy the file(s). Note: copying all but the .jar file is not needed, if these files are already there from a previous deployment. From your local machine:
```bash
$ scp UserDataManager-x.y.z-RELEASE.jar application.yml scim-rp.jks services.json mailchimp.properties tw@tcblsso.ilabt.iminds.be:/srv/opt/usermanager/
```

Create/update a version-independent softlink. Login on the server as root and:
```bash
# cd /srv/opt/usermanager
# ln -sf UserDataManager-x.y.z-RELEASE.jar UserDataManager-current.jar
```

## Running

As root user on the server, stop the previous version, if any, and start the new version:
```
# systemctl stop tcbl-usermanager.service
# systemctl start tcbl-usermanager.service
```

## Stopping

As root user on the server:
```
# systemctl stop tcbl-usermanager.service
```

## Running (the old way)
**Deprecated: does not survive a system reboot**

Log in as tw user.

Check if a usermanager screen session exists:
```bash
$ screen -ls
There is a screen on:
	2094.usermanager	(08/30/2017 03:23:23 PM)	(Detached)
``` 

If there is a screen session (as in the example), connect to it:
```bash
$ screen -r usermanager
```

and stop the running usermanager, if any, with `Ctrl-c`.

If there is no screen session, create one:
```bash
$ screen -S usermanager
```

To start the new usermanager:
 
* version <= 1.1.1
  ```bash
  $ cd /srv/opt/usermanager
  $ java -jar UserDataManager-x.x.x-RELEASE.jar | tee -a log
  ```
  Logging is captured from stdout and appended to `log`.

* version > 1.1.1
  ```bash
  $ cd /srv/opt/usermanager
  $ java -jar UserDataManager-x.x.x-RELEASE.jar
  ```
  Logging is done to a daily rotating logfile specified in `application.yml`.

You can leave the screen session again with `Ctrl-d`.

That's all, folks!

## Stopping (the old way)

Log in as tw user.

Check if a usermanager screen session exists:
```bash
$ screen -ls
There is a screen on:
	2094.usermanager	(08/30/2017 03:23:23 PM)	(Detached)
``` 

If there is a screen session (as in the example), connect to it:
```bash
$ screen -r usermanager
```

and stop the running usermanager, if any, with `Ctrl-c`.

Finally stop the screen
```bash
exit
```
