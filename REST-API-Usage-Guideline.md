# Overview
The ACT platform exposes a set of versioned REST APIs in order to interact with the platform such as adding and retrieving data. The first version of the API `v1` is available under `http://www.example.org/v1/` and uses the default [properties-based access controller](https://github.com/mnemonic-no/act-platform/wiki/Role-Based-Access-Control#properties-based-access-controller). The API endpoints are fully documented with [Swagger](https://swagger.io/) containing a full description of each endpoint (including requests and responses). The Swagger description of the REST API is made available under `http://www.example.org/swagger.json` by the platform. In order to view the API documentation [Swagger UI](https://swagger.io/swagger-ui/) can be utilized by serving a Swagger UI instance from a Web server and pointing it to the correct `swagger.json`. Below are some additional remarks in addition to the endpoint documentation.

# Notes
* With the default access controller the HTTP header *ACT-User-ID* must be sent with every request.
  * This header will identify the user and contains the user's numeric ID as defined in the access controller's properties file.
  * Sending a different header value means executing the request as a different user.
  * Numeric ID's will be converted to UUIDs because the platform operates internally on UUIDs.
* All timestamps (input and output) are formatted as ISO8601 using the following format: `2016-09-28T21:26:22Z`
  * On input also a number in milliseconds since the start of the Unix epoch will be accepted.
  * All timestamps are treated as UTC.
* The following EntityHandlers exist:
  * *IdentityHandler*: It doesn't transform a value, it just stores it in the database as provided through the API.
* The following Validators exist:
  * *TrueValidator*: It accepts a value without any validation. Use carefully!
  * *RegexValidator*: It matches a value against a regular expression. The regular expression must be provided as *validatorParameter*.
* There is no need to create a retraction FactType. The system will create it the first time a fact will be retracted.
* All data will be added to the global namespace `00000000-0000-0000-0000-000000000000` as namespace support is currently not implemented.
* Sources (including *trustLevel* and *confidenceLevel*) are not fully implemented yet. It will default to the current user and its affiliated organization when adding new data.