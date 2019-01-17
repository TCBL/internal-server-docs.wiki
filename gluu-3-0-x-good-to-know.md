# Gluu 3.0.x good to know

## Intro

Some good to know information about Gluu 3.0.x, where x is the minor version number.
So replace the minor version number with yours, if needed.
It is stated explicitly if there are differences between minor version numbers.

## Work around for service start bug

**Due to a bug in version 3.0.1 *and* in version 3.0.2,
documented [here](https://support.gluu.org/installation/3851/connection-refused-http-attempt-to-connect-to-1270018082-localhost-failed/#at20091),
the services inside the container do not start up as expected (except for the first time, during installation)!**

They'd fix this in release 3.0.2... **BUT THEY DIDN'T!**

This work around is derived from the bug documentation but adapted to our installation.

Do what follows as root user on the server (outside the container).

Edit a new script file `/opt/gluu-server-3.0.2/root/fix-restart-services.sh`. Contents:
```bash
#!/bin/bash

# Arguments:
#   $1 - cumulative timeout waiting for services (default: 0)

SECONDS=0
SECONDS_TIMEOUT=${1:-0}

wait_until_running()
{
	# Wait for "$1 " to appear in ps aux, within cumulative timeout period
	while [[ $(ps aux | grep "$1 " | wc -l) -lt 2 ]]; do
		if [[ ${SECONDS} -ge ${SECONDS_TIMEOUT} ]]; then
			return
		fi
		echo Waiting until $1 runs
		sleep 5
	done
	echo Found running $1
}

wait_until_running 'slapd'
wait_until_running 'oxauth'
wait_until_running 'identity'
# (next one only if installed)
wait_until_running 'oxauth-rp'

service solserver stop
service oxauth stop
service identity stop
# (next one only if installed)
service oxauth-rp stop

service solserver start
service oxauth start
service identity start
# (next one only if installed)
service oxauth-rp start
```

Make it executable:
```
# chmod +x /opt/gluu-server-3.0.2/root/fix-restart-services.sh
```

This script, when executed inside the container, will wait until the mentioned services are up and running, then stop them one by one and start them in the right order.
 
The script needs to be executed after each `service gluu-server-3.0.2 start` on the server.

This can be done manually:
```
# service gluu-server-3.0.2 login
(after login, you're root in the container)
(execute the script)
(ignore the complaints about services that are not running...)
(usually the system is stable at the time you get here, so most probably you want to use the default timeout parameter value)
# ./fix-restart-services.sh
(leave the container)
# exit
```

The following instructions guarantee that the script is executed automatically after system reboot.

Main documentation sources:

* <https://www.freedesktop.org/software/systemd/man/systemd.unit.html>
* <https://www.freedesktop.org/software/systemd/man/systemd.service.html>
* <https://www.freedesktop.org/software/systemd/man/systemd.exec.html>


Make a new systemd unit `/etc/systemd/system/fix-gluu.service`. Contents:
```
[Unit]
Description=a selfmade service to fix the startup order of services inside the gluu container
Requires=gluu-server-3.0.2.service
After=gluu-server-3.0.2.service

[Service]
Type=oneshot
RemainAfterExit=true
RootDirectory=/opt/gluu-server-3.0.2
ExecStart=/bin/bash -c '/root/fix-restart-services.sh 120'
KillMode=none

[Install]
WantedBy=multi-user.target
```

Note: the line `RemainAfterExit=true` is mandatory if the TCBL usermanager runs on this server and is started from a dependent service.

Test the service (this is now an alternate method to execute `fix-restart-services.sh` manually):
```
# systemctl start fix-gluu.service
# systemctl status fix-gluu.service
```

This should result in something similar to:
```
● fix-gluu.service - a selfmade service to fix the startup order of services inside the gluu container
   Loaded: loaded (/etc/systemd/system/fix-gluu.service; enabled; vendor preset: enabled)
   Active: active (exited) since Thu 2018-03-22 11:06:22 CET; 35min ago
  Process: 1811 ExecStart=/bin/bash -c /root/fix-restart-services.sh (code=exited, status=0/SUCCESS)
 Main PID: 1811 (code=exited, status=0/SUCCESS)
    Tasks: 123
   Memory: 4.4G
      CPU: 1min 35.180s
   CGroup: /system.slice/fix-gluu.service
           ├─2083 /opt/symas/lib64/slapd -u ldap -g ldap -h ldaps://127.0.0.1:1636/
           ├─2113 /opt/jre/bin/java -server -Xms256m -XX:MaxMetaspaceSize=1536m -XX:+DisableExplicitGC -Dgluu.base=/etc/gluu -Dpython.home=/opt/jython -Dcatalina.base=/opt/gluu/jetty/oxauth
           ├─2222 /opt/jre/bin/java -server -Xms256m -XX:MaxMetaspaceSize=1024m -XX:+DisableExplicitGC -Dgluu.base=/etc/gluu -Dcatalina.base=/opt/gluu/jetty/identity -Dpython.home=/opt/jyth
           └─2333 /opt/jre/bin/java -server -Xms256m -XX:MaxMetaspaceSize=512m -XX:+DisableExplicitGC -Dgluu.base=/etc/gluu -Dcatalina.base=/opt/gluu/jetty/oxauth-rp -Djetty.logging.dir=/op

<Some lines here may complain about services not running. Ignore them. Important is the presence of the next lines>
Mar 22 11:05:37 tcblsso2.ilabt.imec.be bash[1811]: Symas OpenLDAP LDAP services slapd starting...  done.
Mar 22 11:05:53 tcblsso2.ilabt.imec.be bash[1811]: Starting Jetty: . . . OK Thu Mar 22 10:05:53 UTC 2018
Mar 22 11:06:13 tcblsso2.ilabt.imec.be bash[1811]: Starting Jetty: . . . . OK Thu Mar 22 10:06:13 UTC 2018
Mar 22 11:06:22 tcblsso2.ilabt.imec.be bash[1811]: Starting Jetty: . OK Thu Mar 22 10:06:22 UTC 2018
Mar 22 11:06:22 tcblsso2.ilabt.imec.be systemd[1]: Started a selfmade service to fix the startup order of services inside the gluu container.
```

Finally, enable this service to start at system reboot:
```
# systemctl enable fix-gluu.service
```

Reboot, become root again and execute (repeatedly if needed):
```
# journalctl -xe
```

In the output, verify that the `fix-gluu.service` started up after the `gluu-server-3.0.2.service`.

Verify that the Gluu server is online and that login works...   

## Nasty apache2

Under certain circumstances (I don't know which ones), the in-container apache2 refuses to start, when starting the Gluu container.
Result: Gluu not accessible at all.

To fix, login to the container first:
```
# service gluu-server-3.0.2 login
(after login, you're root in the container)
```

Check apache2's status:
```
# service apache2 status
(of course, it's not running, otherwise we wouldn't be here)
```

Check the logfiles in **/var/log/apache2/**.

If these doesn't give an answer, try to start apache2 by hand:
```
# service apache2 start
```

If the output of the start command shows this...:
```
 * Starting Apache httpd web server apache2
(20014)Internal error (specific information not available): AH00058: Error retrieving pid file /var/run/apache2/apache2.pid
AH00059: Remove it before continuing if it is corrupted.
Action 'start' failed.
The Apache error log may have more information.
 *
```
... the solution is to check that **/var/run/apache2/apache2.pid** file.
It may be a zero-length leftover of an earlier bad start.
If so, delete that file and try again.

If apache starts finally, the best thing is to exit the container, stop it and start it again,
to see if all works well know. Don't forget the **Work around for service start bug**.

## Make a backup

Making a backup of the Gluu server can be done in line with <https://gluu.org/docs/ce/3.0.1/operation/backup/> and taking
care of the above work around for service start bug, by calling a script.

Outside the container (for an example filename):
```
# cd /opt
# (or cd /srv/opt )
# ./backup-gluu-3.0.2.sh 20170613-right-after-install
## or, avoiding Gluu restart:
# ./backup-gluu-3.0.2.sh 20170613-right-after-install do-not-restart

```
At the end, if Gluu restart was not avoided, the script brings you inside the container. Follow the printed instructions!

Remark: if `/opt/gluu-server-3.0.2/` is a softlink, put and execute the script not in `/opt`, but in the parent folder of the linked `gluu-server-3.0.2/`!

Contents of the `backup-gluu-3.0.2.sh`:
```bash
#!/bin/bash
#
# Documentation see help_me() below.

help_me()
{
    cat << _EOF
Stop, backup and optionally restart gluu-server-3.0.2 (manual action in the end is requested)
Execute as root
Parameters:
  \$1: destination .tgz filename core part, e.g. 20170613-right-after-install
  \$2: optional; if 'do-not-restart': do not restart gluu after the backup
_EOF
}

if [[ $(id -u) -ne 0 ]] ; then help_me ; echo "Please run as root..." ; exit 2 ; fi

if [[ -z "$1" ]] ; then help_me ; echo "Please provide parameter 1..." ; exit 2 ; fi
FILE="gluu-server-3.0.2-$1.tgz"

DO_RESTART=1
if [[ ! -z "$2" ]] ; then
    case "$2" in
        do-not-restart) DO_RESTART=0 ;;
        *) help_me ; echo "Please provide a valid value for parameter 2..." ; exit 2 ;;
    esac
fi

echo "1. Stopping the gluu server"
service gluu-server-3.0.2 stop
echo "2. Making backup to $FILE"
tar cvzf $FILE gluu-server-3.0.2/

if [[ ${DO_RESTART} == 0 ]] ; then echo "3. On your request: NOT restarting the gluu server" ; exit 0 ; fi

echo "3. Starting the gluu server"
service gluu-server-3.0.2 start
echo "4. Logging you in to the gluu server"
echo "--> YOU MUST EXECUTE ./fix-restart-services.sh THERE AND THEN exit"
service gluu-server-3.0.2 login
echo "5. Glad you're back - this is the end of the gluu backup"
```

## Add support for more hashed passwords

You may need this after importing users from Gluu 2.4.4, because OpenDJ used SSHA-512 as a default.

This solution adds SSHA-512, SSHA-384, SSHA-256, SHA-512, SHA-384 and SHA-256 hashed passwords.

Found at <https://kb.symas.com/knowledge-base/symas-openldap/2-4-44-2/man5-File-Formats-and-Conventions2-4-44-2/pw-sha2-SHA2-Password-hashing-module2-4-44-2/>.

Outside the container, edit `/opt/gluu-server-3.0.2/opt/symas/etc/openldap/slapd.conf`.

- Below this line:
```
moduleload      pw-bcrypt.la
```

- add this line:
```
moduleload      pw-sha2.la
```

- Change this:
```
password-hash {BCRYPT}
```

- into this:
```
#password-hash {BCRYPT}
password-hash {SSHA512}
```

Restart the gluu-server.

Test by logging in with an imported use whose password was {SSHA-512} encrypted.

## Creating new users in the GUI fails after upgrade
After an upgrade from 2.4.4, the new user's Status fields is not a dropdown field
and after clicking "Add", the GUI displays "System error" and in the logfile
`/opt/gluu/jetty/identity/logs/oxtrust-2017-06-14-1.log`, I see:

```
(...)
Caused by: java.lang.NullPointerException
	at org.gluu.oxtrust.action.UpdatePersonAction.save(UpdatePersonAction.java:177) ~[classes/:?]
(...)
```

This looks exactly as <https://github.com/GluuFederation/oxTrust/issues/447>.






