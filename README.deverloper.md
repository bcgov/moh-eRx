# Developer README

This repository contains a set of ASP.NET Core services that expose FHIR-style endpoints and translate them into PharmaNet HL7 v2 transactions. The important thing to understand is that the API layer is intentionally thin: controllers accept incoming requests, shared infrastructure parses and authorizes them, and a downstream service forwards the payload to PharmaNet.

## What developers need to know first

Most services in this repo follow the same pattern:

1. A resource-specific controller receives an HTTP request.
2. A shared base controller reads the raw body, parses the incoming FHIR payload, and extracts the embedded HL7 v2 message.
3. Authorization validates the caller before anything is sent upstream.
4. A shared service layer converts the request into the outbound Pharmanet message model and hands it to the delegate layer.
5. The response is transformed back into a FHIR document and returned to the client.

## Authorization checks

The authorization layer is implemented in the shared common code under Services/Common/src and is applied before the request is forwarded to PharmaNet.

### Required authentication

Every protected endpoint expects a valid JWT bearer token issued by the configured OpenID Connect provider. In practice, that means:

- the caller must present an Authorization: Bearer <token> header;
- the token must be signed and validated by the configured authority;
- the token must be accepted by the configured audience and issuer settings.

If the token is missing, invalid, expired, or otherwise rejected by ASP.NET Core authentication, the request is treated as unauthenticated and authorization fails.

### Scope checks

The main authorization checks are scope-based:

- FHIR-level policy checks ensure the caller has at least one of the configured scopes from the OpenID Connect settings.
- HL7 v2 message-level checks inspect the parsed HL7 message and determine which scopes are required for that message type and message shape.
- The required scopes are configured in the application configuration under the HL7 v2 authorization section, and the handler compares those values against the scopes present in the JWT.

In other words, the service does not just check that a token exists; it checks that the token contains the right scope claims for the operation being requested.

### What is not enforced here

From the code in the current implementation, there are no explicit checks for:

- client IP address or source network range;
- pharmacy ID;
- facility ID;
- practitioner ID;
- organization or tenant membership.

The current authorization logic is centered on authentication and scope claims. If those controls are needed in the future, they would need to be added explicitly in the shared authorization handlers or in the upstream gateway layer.

### How the checks work in practice

The flow is roughly:

1. ASP.NET Core authenticates the JWT.
2. The FHIR scope policy checks that the user is authenticated and has at least one allowed scope.
3. The HL7 v2 authorization handler parses the embedded HL7 message and determines the scopes required for that message type.
4. If the JWT contains one of those required scopes, the request is allowed to proceed; otherwise authorization fails.

## Main classes and responsibilities

- Program and Startup: service entry points and ASP.NET Core startup wiring.
- MedicationRequestController (and similar resource controllers): resource-specific endpoints and routing.
- ServiceBaseController: shared request pipeline for parsing, authorization, and response formatting.
- Hl7Parser: converts between FHIR JSON and HL7 v2 messages.
- PharmanetService: orchestration layer between the API layer and downstream transport.
- IPharmanetDelegate / PharmanetDelegate: outbound integration with the PharmaNet proxy.
- Authorization policy and requirement classes: enforce FHIR and HL7 scope checks.

## Repository layout

- Services/eRXAPI.sln: the main backend solution.
- Services/MedicationRequestService/src: the MedicationRequest service implementation used as the reference pattern.
- Services/Common/src: shared ASP.NET setup, controller base classes, parsers, authorization logic, and transport code.
- Client/src: a sample client that shows how to authenticate and call the APIs.

## Running locally

From the repo root, you can build the main solution with:

```bash
dotnet build Services/eRXAPI.sln
```

To run the MedicationRequest service locally:

```bash
dotnet run --project Services/MedicationRequestService/src/MedicationRequestService.csproj
```

The service exposes resource endpoints under the standard API route pattern and health checks under /healthz for the service-specific controllers.

## Contribution notes

- Prefer changing shared behavior in Services/Common/src rather than duplicating logic in each service.
- Keep controllers thin; most request handling should live in the shared base controller and service layer.
- If you change the request or response contract, update the related service and the sample client as well.
