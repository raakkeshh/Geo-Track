# Geo-Track

Geo-Track is a team prototype for showing nearby vehicle risks on a live map. I worked on driver location tracking, navigation and risk alerts.

## Driver workflow

1. Sign in and allow location access for the session.
2. Review nearby vehicles on the map. An alert draws attention to a potential risk.
3. In the proposed SOS flow, a countdown gives the driver time to cancel an accidental trigger.

## Design

| Component | Responsibility in the prototype design |
| --- | --- |
| HTML, CSS, JavaScript and Leaflet | Display the map and warnings |
| Python and Flask | Handle application requests and alert logic |
| MongoDB Atlas | Store account and alert records |
| Twilio | Proposed delivery channel for calls and messages |

The map depends on fresh location readings. A stale position can look like a current hazard. The countdown also introduces a trade-off between reducing accidental messages and delaying a genuine alert.

## Demonstrating the flow safely

Use simulated coordinates and a mock messaging service. Start with two distant vehicles, move them closer and inspect the warning. Cancel a simulated SOS and verify that no outgoing message is queued. Repeat with location permission denied and check that the map clearly reports missing data.

This prototype has no verified emergency dispatch capability. Do not rely on it for collision prevention or emergency response.

## Next steps

Document the runnable server entry point, add a reproducible location simulator and test delayed GPS updates before evaluating alerts on real devices.

[Project contributor · Pandigunta Rakesh](https://github.com/raakkeshh)

## Team credits

[Original team overview](https://github.com/raakkeshh/Geo-Track/commits/main1/README.md) · #TeamWork
