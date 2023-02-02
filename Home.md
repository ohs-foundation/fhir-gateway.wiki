_FHIR Information Gateway_ is a reverse proxy which controls client access to FHIR
resources on a server by checking requests for authorization to access a FHIR resource
or search query. In combination with an Identity Provider (IDP) and Authorization
server (AuthZ), FHIR Information Gateway enables authorization and
access-control between a client application and a server with FHIR data.

FHIR Information Gateway is designed to be a _FHIR-server agnostic stand-alone service_
that can integrate with any IDP and AuthZ services using standard protocols like
OpenID Connect and OAuth 2.0. Besides the gateway implementation, the repository
also offers a sample deployment architecture with Keycloak as the IDP+AuthZ service;
it has been tested with [HAPI FHIR server](https://hapifhir.io/) and
[Cloud Healthcare API FHIR store](https://cloud.google.com/healthcare-api/docs/how-tos/fhir)
as the FHIR server.

In order to adapt FHIR Information Gateway to your use case, create an [_Access
Checker Plugin_](https://github.com/google/fhir-access-proxy/tree/main/plugins)
to define the logic FHIR Information Gateway uses to make decisions for granting
access. Most users should not need to modify the server code itself.

To get started, [try out FHIR Information Gateway](https://github.com/google/fhir-gateway/wiki/Try-out-FHIR-Information-Gateway)
using Docker.

For more information, check out:
* [The README](https://github.com/google/fhir-gateway/blob/main/README.md)
* The Wiki navigation bar for additional guides