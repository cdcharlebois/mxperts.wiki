Testing a SAML configuration is often a challenge since it requires a lot of coordination between the development team and the team that maintains the IdP system. Using TestShib can help ensure that you have your ducks in a row before you go to the IdP team.

### Description

1. Import the SAML module into your application, and hook it up to your navigation, as outlined in the documentation page [here](https://appstore.home.mendix.com/link/app/1174/)
##### Service Provider (SP) Configuration
1. Configure you app's Service Provider (SP) metadata
1. Download your app's SP metadata as an XML file from `{app_url}/SSO/metadata`
1. Name your file something clear and unique (_sp-metadata-october.xml_ would be a **bad** name.)
##### Identity Provider (IdP) Configuration
2. Visit [TestShib.org](https://www.testshib.org/)
3. On the [Register page](https://www.testshib.org/register.html), upload your SP metadata.
4. Return to your application, and from the SAML configuration page, create a new IdP Configuration
5. Choose an **alias** (like "TestShib.org) and enter `https://www.testshib.org/metadata/testshib-providers.xml` for the **IdP Metadata URL**. 
6. Configure the Request Authentication and then click **Next**.
7. Choose "InCommon Federation" for the **Assertion Type** and choose "givenName" for the **Lookup Attribute**
8. Finish the rest of the configuration as you would for your SAML configuration and you're done!
9. Test your login by enabling this new IdP Configuration and then visit your application in a new incognito window to be redirected to the TestShib.org login page, where it will provide you with credentials to use.
    [[images/testshib.png]]
10. Use those credentials to log in! 🔓 

### Further Work

### Used By