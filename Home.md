# Web Service
A service that is made available over the web.
Allows two different m/c, different codes to interact with each other.
Allows code to call web service in other languages.
Whenever we share a contract/ code to the consumer, we do that through xml/JSON(WSDL document).

## WSDL - Web Service Description Language
Describes the web service in XML format that different technologies can understand.

## SOAP - Simple Object Access Protocol
Language/format that is used to encode/decode messages

## UDDI - Universal Description Discovery and Integration
Yellow pages of Web Service.
Registry where new web services are registered.
Anyone wants to consume will query to this UDDI to fetch the WSDL.

## SEI - Service EndPoint Interface
Conversion of a java object to a SOAP message.
Depending upon the language, the SEI will be generated.

## Stub and Skeleton

Stub and skeleton are counterparts in a web service setup. Skeleton belongs to service provider side and stub belongs to receiver side. At lower level stub and skeleton communicate with each other. From client side the business objects communicates with stub objects and stub takes the responsibility form the message and invoke the web service. Once the invoking is done, at service provider side, skeleton is the parallel object for stub and it receives the request message and understands it and passes on the information to service side business objects.