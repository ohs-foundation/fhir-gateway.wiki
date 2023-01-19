_FHIR Information Gateway_ is a reverse proxy which controls client access to FHIR
resources on a server by checking requests for authorization to a FHIR URL or
search query. In combination with an Identity Provider (IDP) and Authorization
server (AuthZ), FHIR Information Gateway enables authorization and
access-control between a client application and a server with FHIR data.

FHIR Information Gateway is designed to be a _FHIR-agnostic stand-alone service_
that can integrate with any openConnect compliant IDP+AuthZ provider. It has
been tested with [Keycloak](https://www.keycloak.org/) as the IDP+AuthZ provider
and supports [Cloud Healthcare API FHIR
store](https://cloud.google.com/healthcare-api/docs/how-tos/fhir) or [HAPI FHIR
server](https://hapifhir.io/) as the FHIR data server.

In order to adapt FHIR Information Gateway to your use case, create an [_Access
Checker Plugin_](https://github.com/google/fhir-access-proxy/tree/main/plugins)
to define the logic FHIR Information Gateway uses to make decisions for access
requests. Most users should not need to modify the server code itself.

To get started, [try out FHIR Information Gateway](https://github.com/google/fhir-access-proxy/wiki/Try-out-FHIR-Information-Gateway)
using Docker.

For more information, check out:
* [The README](https://github.com/google/fhir-access-proxy/blob/main/README.md)
* The Wiki navigation bar for additional guides