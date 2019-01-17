# Gluu 3.0.x installation

## Intro

Full installation of Gluu Server Community Edition (CE) 3.0.x, where x is the minor version number.
So replace it throughout this document with the right number.
It is stated explicitly if there are differences between minor version numbers.

## Notes

* Started from documentation `https://gluu.org/docs/ce/3.0.x/installation-guide/`.

## Prepare machine

Edit `/etc/security/limits.conf` and add lines:
```
* soft nofile 65536
* hard nofile 262144
```

Edit `/etc/pam.d/login` and add lines:
```
session required pam_limits.so
```

Edit `/proc/sys/fs/file-max` and increase the file descriptor size (if lower than...):
```
65535
```

Setting the file descriptor limit to the hard limit set in `/etc/security/limits.conf` above, using:
```
# ulimit -n unlimited
```
as documented, does not work, but becomes effective anyway after system restart... 

Restart the system
```
# reboot now
```

This is a good time to bring your system up to date first:
```
# apt-get update
# apt-get upgrade
```


## Uninstall previous Gluu Server Package

For previous 3.0.x installations, see [Gluu 3.0.x uninstallation](gluu-3-0-x-uninstallation).

**Important: not uninstalling a previous 3.0.x version will result in the next lines appearing during installation of the new package below:**
```
insserv: script gluu-server-3.0.2: service gluu-server already provided!
insserv: exiting now!
update-rc.d: error: insserv rejected the script header
```

**This may seem harmless, but it will result in destroying the new installation in later system upgrades!!!**

## Install Gluu Server Package

Add Gluu Repository
```
# echo "deb https://repo.gluu.org/ubuntu/ xenial main" > /etc/apt/sources.list.d/gluu-repo.list
```
 	
Add Gluu GPG Key
```
# curl https://repo.gluu.org/ubuntu/gluu-apt.key | apt-key add -
```

Update/Clean Repo
```
# apt-get update
```

**OPTIONAL**
 
Create a softlink to the real location if you want to install Gluu on a different location than `/opt/gluu...`.
This is the layout:

```
/opt/gluu-server-3.0.x -> /srv/opt/gluu-server-3.0.x
```
So here `/opt/gluu-server-3.0.x` is a soft link to the real location `/srv/opt/gluu-server-3.0.x`. 
Mind that the real location **MUST** have `/opt/gluu-server-` in its path; the start script counts on this. To accomplish this link:

```
# mkdir -p /srv/opt/gluu-server-3.0.x
# ln -s /srv/opt/gluu-server-3.0.x /opt/gluu-server-3.0.x
```

See also [Gluu 3.0.x uninstallation](gluu-3-0-x-uninstallation) for the consequences when uninstalling.

**END OPTIONAL**

Install Gluu Server
```
# apt-get install gluu-server-3.0.x
```

## Run setup.py in the container

Start the Gluu Server

```
# service gluu-server-3.0.x start
```

Log in to the container and start setup.py:
```
# service gluu-server-3.0.x login
(after login, you're root in the container)
# cd /install/community-edition-setup
# ./setup.py
```

Information entered to complete the installation (in this example for server tcblsso2.ilabt.imec.be):
```
Enter IP Address [193.191.148.176] : 
Enter hostname [localhost] : tcblsso2.ilabt.imec.be
Enter your city or locality : Gent
Enter your state or province two letter code : VLG
Enter two letter Country Code : BE
Enter Organization Name : TCBL
Enter email address for support at your organization : <your email address>
Enter maximum RAM for applications in MB [3072] : 
Optional: enter password for oxTrust and LDAP superuser [NfauQAx3XFPi] : <the password> 
Install oxAuth OAuth2 Authorization Server? [Yes] : 
Install oxTrust Admin UI? [Yes] : 
Install LDAP Server? [Yes] : 
Install Apache HTTPD Server [Yes] : 
Install Shibboleth SAML IDP? [No] : 
Install Asimba SAML Proxy? [No] : 
Install oxAuth RP? [No] : Yes (for development/test server) | No (for production server)
Install Passport? [No] : 
Install JCE 1.8? [Yes] : 
You must accept the Oracle Binary Code License Agreement for the Java SE Platform Products to download this software. Accept License Agreement? [Yes] : 
(...)
Proceed with these values [Y|n] 
(...)
Gluu Server installation successful! Point your browser to https://tcblsso2.ilabt.imec.be
```

Leave the container:
```
# exit
```

## Test the web interface

At this moment you have an empty Gluu server running, with a self-signed certificate.

To test the identity webapp, surf to `https://${your.gluu.server.host.name}` and add an exception if it complains about security.
Later on, we'll install an official certificate...
Log in to the webapp with username *admin* and the password of the LDAP superuser (see above or in setup.properties.last).

Browse a bit around and discover the interface, without making any changes for the time being.
We'll collect all detailed configuration information on a separate wiki page per server.

You can also visit the OpenID test client at `https://${your.gluu.server.host.name}/oxauth-rp` if you like...

Finally, log out from the identity webapp.

## Make sure the gluu server survives a system reboot

In the server (outside the container):
```
# systemctl enable gluu-server-3.0.x.service
```

To test:
```
# reboot now
(... re-login here ...)
# systemctl status gluu-server-3.0.x.service
(... redo the above some times until it displays (in green): "Active: active (running)"
```

**Important: take care here of
[this work around for a service gluu-server-3.0.x start bug](gluu-3-0-x-good-to-know#work-around-for-service-start-bug).**

Test further by visiting the identity webapp as done above.

## Install a CA signed certificate

See also <https://gluu.org/docs/ce/3.0.1/admin-guide/certificate/>.
 
The sysadmin at iLab.t will deliver three files like these:
```
tcblsso.ilabt.key
tcblsso_ilabt_iminds_be.crt
DigiCertCA.crt
```

In the server (outside the container), copy these files to the container's certificates folder:
```
# cp tcblsso.ilabt.key /opt/gluu-server-3.0.x/etc/certs
# cp tcblsso_ilabt_iminds_be.crt /opt/gluu-server-3.0.x/etc/certs
# cp DigiCertCA.crt /opt/gluu-server-3.0.x/etc/certs
```

Login to the container:
```
# service gluu-server-3.0.x login
```

Rename the first two files to httpd.*, after making a backup of the current ones:
```
# cd /etc/certs
# mv httpd.key httpd.key.previous
# mv httpd.crt httpd.crt.previous
# mv tcblsso.ilabt.key httpd.key
# mv tcblsso_ilabt_iminds_be.crt httpd.crt
```

Edit `/etc/apache2/sites-available/https_gluu.conf` to also use the chain file, by adding the 3rd line after the existing lines:
```
SSLCertificateFile /etc/certs/httpd.crt
SSLCertificateKeyFile /etc/certs/httpd.key
SSLCertificateChainFile /etc/certs/DigiCertCA.crt
```

Make a `httpd.der` and import it into the java keystore, after deleting the existing entry to avoid
replication and issues after importing the certificates (default pw of keystore is `changeit`):
```
# cd /etc/certs
# openssl x509 -outform der -in httpd.crt -out httpd.der
# (check whether you're addressing the right keystore file, next should display the previous entry)
# /opt/jre/bin/keytool -list -keystore /opt/jre/jre/lib/security/cacerts | grep tcblsso2.ilabt.imec.be_httpd
# /opt/jre/bin/keytool -delete -alias tcblsso2.ilabt.imec.be_httpd -keystore /opt/jre/jre/lib/security/cacerts
# /opt/jre/bin/keytool -importcert -file httpd.der -alias tcblsso2.ilabt.imec.be_httpd -keystore /opt/jre/jre/lib/security/cacerts 
```
Answer the question(s)...

Restart LDAP server, apache2 and Jetty services.
```
# service solserver stop
# service apache2 stop
# service oxauth stop
# service identity stop
# (next one only if installed)
# service oxauth-rp stop

# service solserver start
# service apache2 start
# service oxauth start
# service identity start
# (next one only if installed)
# service oxauth-rp start
```

Leave the container:
```
# exit
```

Now you can test the certificate by visiting the identity webapp one more time.

Before doing that however, it is a good idea to delete the certificate exception for the gluu server from your browser.

Once at the webapp, notice the browser does not ask for a new exception, but shows an indication of a secure site, e.g. a green
icon to the left of the address bar. 

## Reverse proxy

In order to serve additional web applications through HTTPS port 443 on the same physical server running Gluu,
the Apache server *inside* the Gluu server needs to be set up to act as reverse proxy for it.
An example web application is the [User Data Manager](https://github.com/TCBL/tcbl-user-data-manager).

The file to modify inside the Gluu container is `/etc/apache2/sites-available/https_gluu.conf`.
Relevant modifications (right above the line `</VirtualHost>`), here as an example for the User Data Manager:
```
# --- IDLab begin

# Reverse proxy so that requests to /usermanager are forwarded via AJP to port 8445
ProxyPass        /usermanager ajp://localhost:8445/usermanager

# --- IDLab end
```

The practical final file is available in the `tcblsso-gluu` directory of <https://github.com/TCBL/internal-server-docs>.

Sequence of operations, to follow once the final `/etc/apache2/sites-available/https_gluu.conf` is in place: 
```
(Login to the container:)
# service gluu-server-3.0.x login

(Enable the necessary Apache module:)
# a2enmod proxy_ajp

(Restart Apache and all running services, just to be sure:)
# service solserver stop
# service apache2 stop
# service oxauth stop
# service identity stop
# (next one only if installed)
# service oxauth-rp stop

# service solserver start
# service apache2 start
# service oxauth start
# service identity start
# (next one only if installed)
# service oxauth-rp start

(Leave the container:)
# exit
```

## Configure

See [our specific page](gluu-configuration)
 
## Customizing public pages

See [our specific page](gluu-customizing-public-pages)
 


