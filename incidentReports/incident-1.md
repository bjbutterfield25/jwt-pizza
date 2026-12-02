# Incident: 2026-12-02 17-05-00

## Summary

Between 17:05 and 17:08 UTC, users experienced errors while placing pizza orders. This was triggered during a planned system resilience test. I identified the issue immediately and restored full service within three minutes. I will work on improving error resilience and monitoring in order to mitigate customer impact in the future. 

## Detection

The incident was detected at 17:05 UTC when I received an email from Grafana. This alert was set up to be triggered whenever there were pizza creation errors.

Upon receiving the alert, I investigated the application logs and identified an HTTP 500 error associated with a POST request to `/api/order`. Inspection of the response body revealed that the failure originated from the external pizza factory service.

The existing monitoring system successfully detected the failure introduced by chaos testing. Time to detection could potentially be improved by implementing a dedicated panel or dashboard just for errors. My current implementation has all of the logs in one panel, so I had to scroll through various other logs to find the logs containing the error.

## Impact

Between 17:05 and 17:08 UTC, the application experienced pizza creation errors due to an intentionally injected failure in the pizza factory service. 

Affected requests to the `/api/order` endpoint returned HTTP 500 errors, which prevented successful order fulfillment. Although all pizza orders failed during this incident, the observed incident window was only about three minutes.

## Timeline

All times are UTC.

- _17:05_ - Received a Grafana alert indicating pizza creation errors
- _17:06_ - Investigated application logs and identified an HTTP 500 error associated with a POST request to `/api/order`
- _17:06_ - Inspected the request body and determined that it appeared to be normal
- _17:06_ - Identified the pizza factory fulfillment error and the chaos remediation link included in the response body.
- _17:07_ - Followed the remediation link to end the injected failure and received confirmation that the problem had been resolved
- _17:08_ - Grafana alert cleared
- _17:08-17:30_ - Continued monitoring the application for any other errors or abnormal behavior
- _17:30_ - Concluded post-incident monitoring after observing normal system behavior

## Response

Upon receiving the alert at 17:05 UTC, I immediately began investigating the application logs through the Grafana pizza dashboard.

The logs revealed an HTTP 500 error associated with a POST request to `/api/order`. The request body appeared normal, but the response body contained the following error message:

`Failed to fulfill order at factory`

The response also included a `followLinkToEndChaos` field containing a remediation URL. I followed the provided link to terminate the chaos-induced failure and received the following confirmation:

`Problem resolved. Pizza is back on the menu!`

The Grafana alert cleared at 17:08 UTC. I continued monitoring the application until 17:30 UTC to verify that the system remained stable.

No significant delays or obstacles were experienced during the response.

## Root cause

The root cause of the incident was an intentionally injected failure in the external pizza factory service as part of chaos testing. This injected failure prevented the pizza factory from successfully fulfilling orders. This caused the application's `/api/order` endpoint to return HTTP 500 errors.

## Resolution

The incident was resolved by following the remediation URL provided in the error response. This terminated the intentionally injected failure in the pizza factory service. The remediation endpoint returned the confirmation that the problem had been resolved, and the Grafana alert cleared at 17:08 UTC. 

The application was monitored for an additional 22 minutes, until 17:30 UTC, to verify that the system remained stable and that the errors did not recur. 

Time to mitigation could be improved by documenting the remediation procedure in an incident response playbook and including relevant troubleshooting instructions directly in the Grafana alert. 

## Prevention

Although this test demonstrated that the existing monitoring system could detect pizza creation failures, the application's resilience and the effectiveness of the incident response process can still be improved to prevent major outages in the future. I can improve my incident response process by what was learned during this incident so that another major outage can be remediated in a timely manner in the future.

Future chaos testing can be used to validate these improvements and ensure that the application and incident response process remain effective when external dependencies fail. 

## Action items

- Create a separate panel on the dashboard of just error logs
- Document the process of how to recover from this incident and put it into the Grafana alert
