Poll app uses your Microsoft 365 subscription to host the app and to store any user data

## Poll App package

The Poll message extension app is implemented as a React application. Poll app views are built using UI components from [NorthStar UI](https://fluentsite.z22.web.core.windows.net/) and [Office UI Fabric React](https://github.com/OfficeDev/office-ui-fabric-react).

The app package contains the following -

* actionManifest JSON file
* Assets files like app icons, string files etc 
* Different app views for Poll creation, Poll response, Poll results. 
* Dependent node packages.

## Poll App data storage 

Your Microsoft 365 subscription is leveraged to store the data collected as part of the Poll app in form of Poll question & options, Poll responses and Poll results.

Note: Poll app is currently not supported for customers with M365 billing region as Canada, South Africa and United Arab Emirates because of data residency issues.