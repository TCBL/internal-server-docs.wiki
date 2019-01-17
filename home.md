# TCBL Internal server documentation wiki home page

## Intro

Wiki documentation about the servers and software set up by IDLab (imec) for the project TCBL,
in the context of Single Sign On (SSO), on imec infrastructure.

Throughout the pages, the following conventions apply (unless overriden locally):
* Commands preceeded by `$` can be run as normal user
* Commands preceeded by `#` need to be run as root
* *Edit file* on a system file should be executed as: `# cp file file.dist && your-favorite-editor file`.

The documentation here is considered "internal", or "for sysadmins maintaining the server(s)".

See also the [external TCBL SSO documentation wiki, on GitHub](https://github.com/TCBL/single-sign-on-docs/wiki) (external link).


## (Physical) servers

* [Production server (tcblsso.ilabt.iminds.be) info](server-info)
* [Development server (tcblsso2.ilabt.imec.be) info](server-info-dev)
* [Server installation](server-installation)
* [Server maintenance](server-maintenance)

## Gluu server

* [Gluu 3.0.x installation](gluu-3-0-x-installation)
* [Gluu 3.0.x uninstallation](gluu-3-0-x-uninstallation)
* [Gluu configuration](gluu-configuration)
* [Gluu customizing public pages](gluu-customizing-public-pages)
* [Gluu 3.0.x good to know](gluu-3-0-x-good-to-know)

## Gluu clients

* [Setting up a SCIM 2.0 client](scim-2-0-setup): [SCIM](http://www.simplecloud.info/) is a protocol to manage users (add, delete, update, ...).
* [Gluu client registration](gluu-client-reg)

## Usermanager

* [Project page with general build & run instructions](https://github.com/TCBL/tcbl-user-data-manager) (external link)
* [Deployment on production server](usermanager-on-production)

## TCBL info

* [Coordinates and contacts about the OpenID Connect clients in the TCBL project](tcbl-clients-info)

## Other

* [Gluu server and Usermanager migration](migration)

