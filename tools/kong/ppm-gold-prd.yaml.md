# PharmaNet Production Kong Configuration

Kong is the API gateway product that BC Gov uses in front of services exposed at *.api.gov.bc.ca, including HNS‑ESB and the PharmaNet (PNET) API.

IOW the Kong API Gateway (often “Kong CE” in our docs), which:

- Terminates HTTPS at *.api.gov.bc.ca
- Acts as a reverse proxy to internal services (e.g., HNS‑ESB, PNET API in OpenShift)
- Applies security plugins (JWT/OAuth token validation, IP restrictions, rate limiting, etc.)
- Provides API management features: logging, metrics, client registration, API publishing via the API Services Portal

---

## Overview

`ppm-gold-prd.yaml` is a Kong API Gateway configuration file for the **PharmaNet Health Services Production environment** (Gold cluster). Kong is an API Gateway that sits between clients and backend microservices, handling routing, authentication, and other cross-cutting concerns.

This configuration file defines 9 backend services that expose FHIR-based healthcare APIs to external clients through a single public endpoint (`pnet.api.gov.bc.ca`).

---

## Document Structure

This YAML file follows Kong's **Declarative Configuration format** (version 1.1). It contains:

- **Format version**: Specifies the Kong configuration syntax version
- **Services**: Backend microservices and how to reach them
- **Routes**: URL paths and methods that map to services
- **Plugins**: Middleware that intercepts and processes requests (in this case, JWT authentication)

---

## File-Level Configuration

```yaml
_format_version: "1.1"
```

This declares that the configuration uses Kong's format version 1.1. This affects how Kong parses and interprets the file.

---

## Services Overview

Each service represents a backend microservice running in the OpenShift cluster. The configuration defines 9 services:

| Service | Purpose | Internal Address |
|---------|---------|------------------|
| ClaimService | Manages health insurance claims | `claimservice-prd-ppmservice.d027a8-prod.svc:8080` |
| ConsentService | Manages patient consent records | `consentservice-prd-ppmservice.d027a8-prod.svc:8080` |
| LocationService | Manages healthcare facility locations | `locationservice-prd-ppmservice.d027a8-prod.svc:8080` |
| MedicationDispenseService | Manages dispensed medications | `medicationdispenseservice-prd-ppmservice.d027a8-prod.svc:8080` |
| MedicationRequestService | Manages medication requests/prescriptions | `medicationrequestservice-prd-ppmservice.d027a8-prod.svc:8080` |
| MedicationService | Manages medication catalog data | `medicationservice-prd-ppmservice.d027a8-prod.svc:8080` |
| MedicationStatementService | Manages patient medication history | `medicationstatementservice-prd-ppmservice.d027a8-prod.svc:8080` |
| PatientService | Manages patient demographics | `patientservice-prd-ppmservice.d027a8-prod.svc:8080` |
| PractitionerService | Manages practitioner/provider data | `practitionerservice-prd-ppmservice.d027a8-prod.svc:8080` |

---

## Understanding the Service Structure

Each service follows this pattern:

```yaml
- name: Health.PharmaNet.PRD.ClaimService                    # Service identifier
  host: claimservice-prd-ppmservice.d027a8-prod.svc         # Internal Kubernetes DNS name
  port: 8080                                                  # Port the service listens on
  protocol: http                                              # Communication protocol
  path: /api/v1/claim                                         # Base path for backend service
  routes:                                                     # URL patterns clients use
    # ... route definitions ...
  tags:                                                       # Metadata for organizing config
    - OAS3_import
    - ns.ppm-gold-prd
```

### Host Address Explained

The `host` field uses Kubernetes internal DNS naming:
- `claimservice-prd-ppmservice` = service name in the namespace
- `d027a8-prod` = OpenShift project/namespace
- `svc` = service (not a pod)

This means Kong can only reach these services from within the OpenShift cluster. Public clients connect through Kong to `pnet.api.gov.bc.ca`.

---

## Routes: Mapping Public URLs to Services

Routes define how external client requests map to backend services:

```yaml
routes:
  - name: PRD-ClaimService                    # Route identifier
    methods:
      - POST                                  # Only POST requests accepted
    hosts:
      - pnet.api.gov.bc.ca                    # Public domain name
    paths:
      - /api/v1/Claim                         # Public URL path
    strip_path: true                          # Remove "/api/v1/Claim" before forwarding
    tags:
      - OAS3_import
      - ns.ppm-gold-prd
    plugins:
      # ... authentication plugin ...
```

### How `strip_path` Works

- **Client request**: `POST https://pnet.api.gov.bc.ca/api/v1/Claim`
- **strip_path: true** removes `/api/v1/Claim`
- **Forwarded to backend**: `http://claimservice-prd-ppmservice.d027a8-prod.svc:8080/api/v1/claim`

Note the lowercase `claim` in the backend path vs. uppercase `Claim` in the public path. The 'strip' has removed /api/v1/Claim but Kong has added /api/vi/claim. 

---

## Authentication: JWT-Keycloak Plugin

Every route uses the **jwt-keycloak** plugin for request authentication. This ensures only authorized clients can access the APIs.

### Plugin Configuration Breakdown

```yaml
- name: jwt-keycloak                          # Plugin type
  tags: [ns.ppm-gold-prd]                     # Namespace tag
  enabled: true                                # Plugin is active
  config:
    algorithm: RS256                           # RSA signature verification algorithm
    allowed_iss:
      - https://common-logon.hlth.gov.bc.ca/auth/realms/moh_applications
                                              # Only tokens from this issuer accepted
    well_known_template: https://common-logon.hlth.gov.bc.ca/auth/realms/moh_applications/.well-known/openid-configuration
                                              # URL where public keys are published
    run_on_preflight: true                    # Authenticate OPTIONS requests
    claims_to_verify:
      - exp                                   # Verify token expiration time
    iss_key_grace_period: 10                  # 10-second grace period for key rotation
    maximum_expiration: 0                     # No maximum token age (0 = unlimited)
    uri_param_names:
      - jwt                                   # Accept JWT as ?jwt=<token> query param
    consumer_match_claim: azp                 # Match requests to Kong consumers via azp claim
    consumer_match: false                     # Disabled consumer matching validation
    consumer_match_claim_custom_id: false     # Don't use custom ID for matching
    consumer_match_ignore_not_found: false    # Raise error if consumer not found
    
    # Below are set to null/empty (not used):
    client_roles: null
    cookie_names: []
    scope: null
    roles: null
    realm_roles: null
    anonymous: null
```

### Key Authentication Concepts

**JWT Token**: A digitally signed JSON object containing claims (data). The token proves the client's identity.

**RSA256 Algorithm**: The Keycloak server signs tokens with a private key. Kong verifies the signature using Keycloak's publicly published key.

**Token Issuer (`iss`)**: Only tokens from `https://common-logon.hlth.gov.bc.ca/auth/realms/moh_applications` are accepted. Tokens from any other issuer are rejected.

**OpenID Connect Discovery**: Kong fetches Keycloak's public keys from the `.well-known/openid-configuration` endpoint. This enables automatic key rotation without redeploying Kong.

---

## Tagging System

Services and routes use two consistent tags:

- **`OAS3_import`**: Indicates this configuration was generated from an OpenAPI 3.0 specification. Useful for tracking auto-generated vs. manual configuration.
- **`ns.ppm-gold-prd`**: Namespace tag indicating this belongs to the production PPM Gold environment. Useful for bulk operations targeting a specific environment.

---

## Why This Architecture?

### Advantages of Centralizing Through Kong

1. **Single Entry Point**: One domain (`pnet.api.gov.bc.ca`) instead of 9 separate service endpoints
2. **Consistent Authentication**: All services enforce the same JWT authentication policy
3. **Simplified DNS**: External clients don't need to know internal Kubernetes DNS names
4. **Service Isolation**: Services remain invisible to the public internet
5. **Cross-Cutting Concerns**: Rate limiting, request logging, and transformations can be added globally or per-route without modifying backend code

---

## Deployment and Updates

### How This File Is Used

1. **Save this YAML**: Check it into version control
2. **Deploy to Kong**: Use Kong's Admin API or a GitOps tool (e.g., ArgoCD) to apply this configuration
3. **Automatic Sync**: Kong's controller continuously reconciles the cluster state with this configuration

### Key Considerations

- **No External Clients**: Services only accept traffic from Kong (within the cluster)
- **Service Discovery**: Kong expects services at the exact DNS names specified (must exist in Kubernetes)
- **Public Endpoint**: `pnet.api.gov.bc.ca` must have a DNS record and TLS certificate pointing to Kong's ingress
- **Keycloak Connection**: Kong must reach `https://common-logon.hlth.gov.bc.ca` to verify tokens

---

## Common Troubleshooting

### "Upstream service not found"
- Verify the service name exists: `oc get svc -n d027a8-prod | grep claimservice`
- Check the service is running: `oc get pods -n d027a8-prod`
- Verify Kong can reach the namespace

### "Invalid token" errors
- Verify the Keycloak issuer URL is correct
- Check that clients are sending tokens in the query parameter: `?jwt=<token>`
- Verify tokens are not expired

### "Connection refused"
- Confirm the backend service is listening on port 8080
- Check for network policies blocking traffic: `oc get networkpolicy`
- Verify Kong pod can resolve the internal DNS name

---

## Related Files

- **[ppm-dev.yaml](ppm-dev.yaml)**: Development environment configuration
- **[ppm-tr1.yaml](ppm-tr1.yaml)**: Training environment configuration  
- **[ppm-vc1.yaml](ppm-vc1.yaml)**: Validation cluster 1 configuration
- **[ppm-vc2.yaml](ppm-vc2.yaml)**: Validation cluster 2 configuration
- **[ppm-vs1.yaml](ppm-vs1.yaml)**: Staging environment configuration

Each follows the same structure but targets different OpenShift clusters and Keycloak realms.
