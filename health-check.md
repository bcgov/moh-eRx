## Where that message is actually coming from

It is not being generated inside the controller itself. The sender is the pod’s health probe:

1. The deployment probe in deployment.yaml runs a startup probe command, which calls health-check.sh.
2. That script passes an embedded payload to health-check-common.sh.
3. The shell script then POSTs a FHIR DocumentReference containing the HL7 payload to the service’s own local endpoint, /healthz, via localhost.
4. That request hits MedicationRequestController.cs, which forwards it to ServiceBaseController.cs as a health-check request.
5. If it is flagged as a health check, PharmanetDelegate.cs sends it onward to the configured HealthCheckEndpoint.

So the short version is:

- The probe is initiated by Kubernetes/OpenShift via the startup probe.
- The message is built by the shell script, not by the C# controller.
- The controller only receives and processes it.

I also verified the payload currently embedded in the repo’s script decodes to:
- ZCA|||X0|||||||ZPN|0|P|

That means the message you saw in the comment is likely from the probe payload path, though the exact text may differ slightly from your local branch or a previous version.

### Answer

health-check.sh has base64 encoded the message as:

TVNIfF5+XCZ8fHx8fHx8WlBOfDB8UHwNWlpafFREUg1aQ0F8fHwwMA0K

which is:

MSH|^~&|||||||ZPN|0|P|
ZZZ|TDR
ZCA|||00

## deployment.yaml

High level:

* **`startupProbe`** answers the question: **"Has the application finished starting yet?"**

  * Kubernetes/OpenShift expects some applications to take a while to initialize.
  * While the startup probe is failing, it gives the application time to come up instead of assuming it's broken.
  * Once it succeeds, it is no longer used.

* **`readinessProbe`** answers the question: **"Is this application ready to accept user traffic?"**

  * Even after an application has started, it may not be ready (loading data, connecting to databases, etc.).
  * If the readiness probe fails, OpenShift **stops sending requests** to that pod, but **does not restart it**.
  * When it starts passing again, traffic resumes automatically.

For your configuration:

* **Startup**

  * Runs `./health-check.sh` every **60 seconds**.
  * Allows up to **10 failures** before considering startup unsuccessful.
  * After it passes once, startup is considered complete.

The pod is slow to start, and this prevents OpenShift from re-starting the pod.

* **Readiness**

  * Every **20 seconds**, performs an HTTP GET to:

    ```
    http://<pod>:<port>/health
    ```
  * Waits up to **4 seconds** for a response.
  * If it fails **3 times in a row**, the pod is temporarily removed from the load balancer until the check succeeds again.

This is used by OpenShift to determine if the pod is working properly and can receive requests.
