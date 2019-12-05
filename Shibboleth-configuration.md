### Overview
Enabling Shibboleth will require coordination between your site administrators and IT staff. The basic setup involves the installation of a Shibboleth Service Provider (SP), configuration of the application and updates to your organization records to identify their Shibboleth Identity Providers (IdP).

We can not support the installation or configuration of your local Shibboleth SP or IdP. You will need to work with your local IT department to manage these applications.

Caveat: DMPTool belongs to the [InCommon Federation](https://www.incommon.org/federation/) and is registered as a Service Provider in the [Research and Scholarship](https://spaces.internet2.edu/display/InCFederation/Research+and+Scholarship+Attribute+Bundle) category. This affiliation guarantees that we receive the following metadata from participating institutions. If you decide to use the DMPTool codebase you will need to ensure that you receive the following 3 metadata items:

  * eduPersonPrincipalName (a.k.a. eppn) (e.g. John.Doe-university.edu@university.edu)
  * mail (e.g. john.doe@university.edu)
  * Shib_Identity_Provider (e.g. urn:mace:incommon:university.edu)

The following metadata is often provided, but not guaranteed. The system will use it when creating new accounts if available:

  * displayName (e.g. John Doe)
  * givenName (e.g. John)
  * sn (e.g. Doe)

### How it works
  * A user clicks on the 'Your institution' button on the Sign in menu. They are then presented with a list of the organizations in your orgs table. If an org has a Shibboleth entity id defined in the org_identifiers table then the system will call the local Shibboleth SP with the organization's entity id. The SP will then redirect the user to that organization's IdP.
  * After the user logs into their IdP they are sent to the app/controllers/users/omniauth_callbacks_controller.rb. This code then attempts to lookup the user by the eppn or mail value provided by the IdP. If a match is found the user is logged in automatically. If their account is not found they are brought to a page asking them to confirm the information provided by their IdP, accept the terms and conditions and create a new account.
  * If the organization does not have a Shibboleth entity id defined then the user will be presented with a standard email/password login

### Installation
To setup Shibboleth for your installation:

  1. You will first need to ensure that you have a Shibboleth Service Provider (SP) installed on your application server. Installation and configuration of a Shibboleth SP is beyond the scope of this documentation. Please see: (Shibboleth 2 installation guide)[https://wiki.shibboleth.net/confluence/display/SHIB2/Installation]

  2. Enable shibboleth in you config/application.rb by setting the following values:

  * config.shibboleth_enabled = true
  * config.shibboleth_use_filtered_discovery_service = true
  * config.shibboleth_login = '/Shibboleth.sso/Login' (this is the default for most Shib SP installations)
  * config.shibboleth_logout_url = '/Shibboleth.sso/Logout?return=' (this is the default for most Shib SP installations)

  3. Setup shibboleth omniauth in the Devise gem's initializer: config/initializers/devise.rb. See example below.

  4. Setup the entity id information for the applicable organizations. This can be done by manually adding records to the org_identifiers table (make sure that the scheme_id matches the id of 'shibboleth' in the identifier_schemes table) or via the UI's organization details page (recommended). The entity ids for organizations can be found in your Shibboleth SP installation's /var directory as a metadata.xml file.

  5. Add the debug: true option to your Devise initializer. This will display the information your installation is receiving from the Shibboleth IdP. It is extremely useful for testing but should only be used in non-production environments as it halts the omni-auth login process.

  6. Make sure that Shibboleth SP, shibd, is running.

  7. Restart your application so that all of the new configuration information is available

Example of config/initializers/devise.rb
```ruby
config.omniauth :shibboleth, {request_type: :header,
                                uid_field: 'eppn', 
                                info_fields: {email: 'mail', 
                                              name: 'displayName', 
                                              last_name: 'sn', 
                                              first_name: 'givenName', 
                                              identity_provider: 'shib_identity_provider'},
                                extra_fields: [:schacHomeOrganization],
                                debug: false}
```