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

* Annotate the class with @WebService to make a web service call in SOAP.  
* Click on Endpoint under Application tab in Glassfish server. We can see that our wsdl is automatically created. Select the tester link and see the SOAP request & response.
* Adding @WebMethod is optional

* Service First - Write implementation first then generate WSDL.
* Contract/Code First - Generate WSDL first then write implementation.  

*WebMethod(exclude=true) ->Glassfish will not publish this as a web method and will be skipped.  
In a WSDL first approach, writing a throwaway Java classcan give a good starting point.  

Two styles of Binding - DOCUMENT & RPC  
DOCUMENT - by default, schema gets generated in a different file, better for adding validation.  
When RPC is used, no schema gets generated for types. Inline style, used for validation purpose.  

| SOAP | REST |
| --------- | ------- |
| SOAP is a protocol. |	REST is an architectural style.|
| Simple Object Access Protocol. | REpresentational State Transfer.|
| SOAP can't use REST because it is a protocol. | REST can use SOAP web services because it is a concept and can use any protocol like HTTP, SOAP.|
| SOAP uses services interfaces to expose the business logic. | REST uses URI to expose business logic.|
| JAX-WS is the java API for SOAP web services. | JAX-RS is the java API for RESTful web services.|
| SOAP defines standards to be strictly followed. | REST does not define too much standards like SOAP.|
| SOAP requires more bandwidth and resource than REST. | REST requires less bandwidth and resource than SOAP.|
| SOAP defines its own security. | RESTful web services inherits security measures from the underlying transport.|
| SOAP permits XML data format only. | REST permits different data format such as Plain text, HTML, XML, JSON etc.|