# Incident: 2026-12-02 09-10-10

## Summary

Between the hour of 9:10 MST and 9:19 MST on December 2nd 2026, 33 users encountered failures in purchasing pizzas. The event was triggered by an outage at the main Pizza Factory at 9:10 MST originally triggered by the start of chaos testing requested the previous evening. The outage prevented any pizza's from being created thus timing out all purchase attempts. The event was detected by Grafana. The team started working on the event by reviewing the system logs and folloing the resolve chaos link found the in response bodies of purchase requests. 

## Detection

This incident was detected when the Failed Pizza Creation Alert was triggered and Kirk was emailed.

A SMS alert system will be set up by Lee Jensen so that Kirk will notice the alert a few minutes earlier.

## Impact

For 9 minutes between 16:10 UTC and 16:19 UTC on {12/02/26}, our users experienced failures when trying to order pizzas.

This incident affected 33 customers (100% of purchases), who experienced a long delay after attempting to purchase a pizza followed by a timeout failure.


## Timeline

All times are UTC.

- _6:15_ - Chaos testing requetsed from the pizza factory
- _16:10_ - Pizza factory outage began
- _16:10_ - First pizza order failure
- _16:11_ - Grafana alert email sent
- _16:17_ - Initial team member response and examination of logs
- _16:19_ - Chaos testing conclusion link found and accessed
- _16:20_ - Confirmation of stability via test pizza purchase
- _16:21_ - Grafana resolved message confirmed stability
- _16:21_ - Service traffic returns to normal

## Response

After receiving a page at 16:11 UTC, Kirk came online at 16:17 UTC in Grafana. The reviewed the error logs to diagnose the issue 

## Root cause

A chaos test resulted in an outage in the third-party pizza factory, due to no queueing to the factory and expected instant delivery purchase requests timed out causing the delay of purchases.

## Resolution

Service as restored by accessing the end chaos testing link which nearly imediately restored pizza factory functionality and allowed purchases to complete.

## Prevention

While not preventative, having a proper error message that displays to users on the order page when the pizza factory is down may aid users in knowing why things are down. Further, having a system in place to temporarily disable purcahses may mitigate user frustration with the outage.

## Action items

1. Monitor pizza factory status
2. Add visibility to the order page to properly inform users on the state of the service
