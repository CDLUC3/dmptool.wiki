### Index

[Watch a video tutorial about setting up your new DMPTool account](https://youtu.be/GdD3gTqdYSM)

[Enabling Shibboleth](#enabling-shibboleth-institutional-single-sign-on)

[Granting administrator privileges](#granting-administrator-privileges)

[Customizing your institutional profile](#customizing-your-institutional-profile)

[Providing feedback on plans](#providing-feedback-on-plans)

***

### Enabling Shibboleth (institutional single sign-on)

[Participating institutions](https://dmptool.org/about_us) can enable SSO authentication for their users. The setup involves coordination between your institution's Identity and Access Management team and the DMPTool's administrators. Please refer to the sections below for details on your specific configuration.

The DMPTool requires that the following SAML attributes are released:

* eduPersonPrincipalName required (aka eppn, the user's unique identifier)
* mail required (the users email address)
* displayName (the user's first and last name)

Once your institution's identity provider is configured correctly. A DMPTool administrator can authorize your institution to use SSO. Once enabled, your users will be redirected to your institution's login page when they select your institution from the login screen.

If you have users already using the DMPTool will retain their accounts once SSO has been enabled:

*  If the mail your system provides matches the email address your user used to create their account, their existing account will be auto-linked to their eppn and they will login automatically.
*  If the email address does not match, they will be brought to an interim 'Finish creating your account' screen that will allow them to login via their email address and old password. Once they login via their password, their account will be linked. All future logins for the user can then be done via SSO.

## **My institution is a member of the InCommon Federation**

This is the simplest way to enable SSO for your institution. InCommon's [Research and Scholarship](https://incommon.org/federation/research-and-scholarship/) category automatically guarantees that your identity provider releases the correct attributes.

Send us your identity provider's entityID so that we can enable SSO for your users.

## **My institution is a member of [eduGAIN](https://technical.edugain.org/metadata)**

Your institution's identity provider may need to be configured to release the attributes mentioned above for the DMPToool. The DMPTool will also need to be added as a trusted service provider. Your Identity and Access Management team can use the following information to make the necessary changes:

* [Attribute Release Policies](https://github.com/CDLUC3/dmptool/blob/main/docs/sso/dmptool_attribute_release.xml)
* [DMPTool stage/test service provider](https://github.com/CDLUC3/dmptool/blob/main/docs/sso/dmp-stage_metadata.xml)
* [DMPTool production service provider](https://github.com/CDLUC3/dmptool/blob/main/docs/sso/dmp_metadata.xml)

Once that's complete you can send us your identity provider's entityID so that we can enable SSO for your users.

## Testing

Once your institution's identity provider has been configured and SSO has been enabled for your institution within the DMPTool, you can use visit our [SSO Test Pagw](https://dmptool-stg.cdlib.org/cgi-bin/PrintShibInfo.pl) to test the SSO handshake. Select your institution from the dropdown list and click the button. This should bring you to your institution's login page if things were properly configured within the DMPTool. Once you login, you will be redirected back to a test page that should display the attributes mentioned above if things were properly configured within your identity provider.

If your name does not appear in the dropdown list, then you may not be a member of InCommon or eduGAIN. Contact us for more information.
***

### Granting administrator privileges

Select "Users" from the Admin features dropdown menu. You will see a list of all users affiliated with your institution/organization. Click the "Edit" link in the "Edit privileges" column and check the appropriate boxes.
![Screenshot of user privileges window](https://github.com/CDLUC3/dmptool/blob/main/docs/screenshots/privileges.png)

You will see a list of 6 privileges that you can grant individually, or you can check the top-level box to grant all privileges at once. Uncheck the boxes and click Save to remove privileges.

* Manage user privileges: assign privileges to others in your organization; you can only assign the privileges you have yourself
* Manage templates: create new organizational templates, edit existing ones, and customize funder templates
* Manage guidance: create and edit guidance
* Manage organization details: edit organizational details (name, URL, contact email, logo)
* Use API: provides you with an API token and grants rights to harvest info from the tool

***

### Customizing your institutional profile
Select "Organization details" from the Admin features dropdown menu. Add/edit information to display to your affiliated users in the organizational branding banner. If you upload a logo it will replace the DMPTool logo.

A contact email address is required if you wish to enable the "Request feedback" functionality. This will be used to alert you to requests from users at your institution/organization.
![Screenshot of organization details page](https://github.com/CDLUC3/dmp/raw/master/docs/screenshots/org-details.png?raw=true)

***

### Providing feedback on plans
The "Organization details" page contains a second tab: "Request feedback." This is where you can enable the functionality for users at your organization to request feedback on their plans. If enabled, users will see a button to "Request feedback" on the Share tab while writing their plan. When they click the button they will receive an automated email notification (provided by an administrator in the Subject and Message fields below). We suggest that you include details about who will respond to the request and on what timeline. Also note that the sample message below contains special values for the user name %{user_name} and plan name %{plan_name}. If you include these in the message they will automatically populate with the appropriate user name and plan name for each request.
![Screenshot of Organization's request feedback window](https://github.com/CDLUC3/dmp/raw/master/docs/screenshots/request-feedback.png?raw=true)
The administrator contact email will also receive an email notification that a plan has been submitted for feedback. Submitted plans will appear in a Notifications panel on the "Plans" page. From here administrators can click to open the plan in read-only mode and provide comments in the right-hand panel beside each question. When finished commenting, return to the Plans page and click the link to "Complete" your feedback. This will trigger another email notification to the plan owner that you are finished providing feedback on their plan.
![Screenshot of Administrator's Plans page with a feedback request](https://github.com/CDLUC3/dmp/raw/master/docs/screenshots/plans-page.png?raw=true)


