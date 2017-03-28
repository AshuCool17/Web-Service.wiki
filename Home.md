# Web Service
A service that is made available over the web.
Allows two different m/c, different codes to interact with each other.
Allows code to call web service in other languages.
Whenever we share a contract/ code to the consumer, we do that through xml/JSON(WSDL document).

## WSDL - Web Service Description Language
Describes the web service in XML format that different technologies can understand.

## SOAP - Simple Object Access Protocol
Language/format that is used to encode/decode messages.
Uses WSDL for service definition.

## RESTful - Representational State Transfer
No service definition or documentation exists.

## UDDI - Universal Description Discovery and Integration
Yellow pages of Web Service.
Registry where new web services are registered.
Anyone wants to consume will query to this UDDI to fetch the WSDL.

## SEI - Service EndPoint Interface
Conversion of a java object to a SOAP message.
Depending upon the language, the SEI will be generated.

## @Path - Specify a resource

4848 -  Default port of glassfish server
https://localhost:4848/
Starting/Stopping a glassfish server
./asadmin start-domain
./asadmin stop-domain