# Gluu client registration

## Dynamic client registration

### Enable dynamic client registration

Do this only on customer request and disable again as soon as possible.
Let the expiration time at its default value.
This means registration is normally only valid for 24 hours...

* Navigate to `Configuration` -> `JSON Configuration` -> `OxAuth Configuration`.
* Set the value fo attribute `dynamicRegistrationEnabled` to `true`.
* Then click the `Save Configuration` button.

![dynregistration](img/dynreg.png)

### Let the customer execute client registration

Make sure he/she uses a meaningful client name.

Make sure he/she captures his/her client ID and client secret.

Let him/her set as much info as possible during client registration, including the redirect Login URI(s).

Let him/her notify you when the dynamic client registration is completed, and provide you:
* the client name
* the client ID
* (not the client secret...)

### Disable dynamic client registration

Disable client registration as soon as the customer notifies you about the completion of dynamic client registration.

* Navigate to `Configuration` -> `JSON Configuration` -> `OxAuth Configuration`.
* Set the value of attribute `dynamicRegistrationEnabled` to `false`.
* Then click the `Save Configuration` button.

![no_dynregistration](img/no_dynreg.png)

### Complete client information immediately

* Navigate to `OpenID Connect` -> `Clients` -> `(the client with the given name and ID)`.
* Set the value of attribute `Logo URI` to `https://tcblsso.ilabt.iminds.be/resources/logos/login-with-TCBL.png`.
* Set the value of attribute `Pre-Authorization` to `False`; this will require the authorization page after login to a site.
* Set the value of attribute `Persist Client Authorizations` to `True`; this will skip the authorization page for all logins to a site except the first one.
* Set the value of attribute `Client Secret Expires` to `1/1/30 12:00` (which is probably long enough).
* Add any additional Login Redirect URIs.
* Then click the `Update` button.

## Manual client registration
   
* Navigate to `OpenID Connect`-> `Clients`, then click the button `Add Client`.
* Then a form is displayed, where you can fill in the required fields and some optional fields, if necessary. 
* Click `Add` at the bottom.

Complete client information as documented above for dynamically registered clients.
   
For a full explanation, see the
[Gluu docs](https://gluu.org/docs/ce/latest/admin-guide/openid-connect/#client-registration-configuration).