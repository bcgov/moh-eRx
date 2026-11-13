## Application-level logic that inspects the incoming HL7 payload and can block the transaction before it reaches PharmaNet.

There is application-level logic that inspects the incoming HL7 payload and can block the transaction before it reaches PharmaNet.

- In ServiceBaseController.cs, the controller parses the incoming FHIR DocumentReference, extracts the embedded HL7 v2 message, and then calls the authorization service.
- The authorization logic is implemented in Hl7v2AuthorizationRequirement.cs and Hl7v2AuthorizationHandler.cs. It looks at the HL7 message type (from MSH.9) and, based on config, can also match specific segments/fields.
- If the caller’s JWT scopes do not match the required scopes for that message, the code fails authorization and returns a `ChallengeResult`, which results in a 401-style response from the application layer.
- The repo docs also mention this behavior in README.md, where it says the endpoint examines the HL7 v2 transaction type and returns an HTTP 4xx error when permissions are missing.

So your recollection is right: it is not a PharmaNet-side block; it is a service-side authorization gate, and the failure is surfaced as an application-level 401.