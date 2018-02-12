When you first fire up a Mendix hybrid mobile app for iOS, the feedback button doesn't work, thanks to a security policy on iOS whereby the application is only allowed to make requests and load content from `file:///` urls. The content in the feedback widget is hosted at `https://sprintr.home.mendix.com` so it doesn't work 😢 

### Description

To make the feedback button work as it should, you need only to add two lines to your phonegap **config.xml** file:

```xml
<!-- Don't block any requests -->
<access origin="*" />
<!-- Allow links to sprintr.home.mendix.com -->
<allow-navigation href="https://sprintr.home.mendix.com/*" />
```

### Further Work

### Used By