# Common Features
The KMS API will be public facing. It is intended to be used by only authorized clients. The authorization mechanism is TBD
This document describes a **KMS Reference API** that will demonstrate how the actual public facing API should be constructed. 
## RESTful Design Approach
This API will use a RESTful design approach. It likely will not include all the functionality to considered fully restful according to Fielding. We will use these principles where they make sense.
## Base URL
We will use the placeholder {baseUrl} for the actual value that will look something like this
www.att.com/kmsapi
## Versioning
API versioning is required. Major versions will be included in the url using "v" followed by a whole number. A new Major Version is required if the changes will break the previous version. Sub versions, i.e. changes that do break anything, will be identified by a custom HTTP request header when required. So our KMS API url now looks something like this:
www.att.com/kmsapi/v1/
