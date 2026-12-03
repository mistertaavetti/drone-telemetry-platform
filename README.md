# the client: Real-Time Drone Intelligence Platform

> Case study: a three-component platform for AI-assisted drone operations: edge object detection, real-time telemetry ingestion, and a live operations dashboard.
> **Status: in alpha.** Staging and production environments are live; the code is proprietary and this repo documents the build.

---

## The business

the client flies surveillance and aerial imagery missions for clients who need to know what is happening on the ground. Operators work from a controller, aircraft carry the cameras, and a mission is planned and flown. What the client buys is what the flight can tell them: a site watched, a route covered, a thing on the ground found and confirmed while it still matters.

## What was missing

A drone operation is worth what it can tell someone while the aircraft is still up. One mission produces four things at once: where the aircraft is, what the camera is seeing, what the operator makes of it, and whether the machine itself is healthy. Held apart, those four are a flight log and a recording. Joined, they are the product.

That join did not exist. Position reports off the aircraft in the field had nowhere to land, detection on the imagery had nothing to run on, and there was no place to put a result that an operator or a customer could act on. A flight could be flown, but the picture it produced could not be delivered while it still mattered. Every mission's value sat with whoever happened to be watching, and anything after landing was reviewed from the footage.

The gap was structural rather than a defect. The company had aircraft, controllers and operators, and no system underneath them. What made it hard was not the dashboard. It was that the aircraft sits outside the building, on a link that drops, and the answer is wanted while it is in the air.

## What was built

I built the platform underneath the aircraft. A field device at the controller looks at the imagery, and the platform and the operations dashboard sit behind it.

The field device runs detection on board. Frames are not shipped off the aircraft to be analysed elsewhere, so a weak link delays the answer rather than losing it.

The platform receives all of it on routes authenticated per device. Position, device health, imagery and detections are each tied to the device that sent them, and a device can only report for the aircraft it is assigned to.

A mission carries the answer to what is being looked for. The operator selects the classes that matter for that flight, and detections are filtered against that selection before an event is raised. The event list holds what the mission was about, not everything the camera happened to catch.

From there:

- Operators get events pushed as they happen, rather than on a refresh. They acknowledge an event, review the clip attached to the detection behind it, and replay the flight afterwards.
- Access is role based across four levels: viewer, analyst, operator and administrator, with a platform administrator above those. The same rules hold on reads and on the live socket. One organisation cannot see another's telemetry, missions or media.
- Security-relevant actions are written to an audit log that can be queried, so an incident review does not depend on application output.
- The platform ships with its own documentation: the field-to-platform contract for each payload type, the API for each category, the role model, and the audit schema.

```
┌──────────────────────────┐
│ Aircraft and controller  │
└────────────┬─────────────┘
             ▼
┌──────────────────────────┐
│ Field device             │
│ detects on board         │
└────────────┬─────────────┘
             ▼
┌──────────────────────────┐
│ Platform                 │
│ positions, detections,   │
│ media, events            │
└────────────┬─────────────┘
             ▼
┌──────────────────────────┐
│ Operations dashboard     │
│ live map, event list,    │
│ playback                 │
└──────────────────────────┘
```

## What changed

A mission now produces its picture before the aircraft lands. Position, camera, detections and device health arrive in one place, the event list is what an operator acts on, and the clip behind an event is attached to the event rather than hunted for afterwards.

On a deliberately small staging machine it sustained 100 concurrent authenticated connections for 90 seconds, with zero session drops and a 20 to 50 ms server-side round trip. The model recognises six classes of object: boat, motorcycle, person, vehicle, military vehicle and weapon visible.

**What is not yet true.** The platform is in alpha. Detection verification, flight paths and geofences, and report creation are not implemented, and the API returns not-implemented for them. Changing the detection model takes a service restart, and there is no live switch. One field device serves one aircraft, and one aircraft carries one active mission at a time. Under continuous reconnecting, the practical ceiling is around 90 concurrent connections, and every client that dropped reconnected successfully. The staging machine is small on purpose, and those numbers are that limit showing.

## What it proves

A drone flight became a live operational picture, and I can say exactly which parts of it are finished.

## Evidence

The code and the environments belong to the client, so a walkthrough of the dashboard, the event flow and the edge pipeline is available on request.

---

*Case study by David Aloba. [mistertaavetti.davidaloba.com](https://mistertaavetti.davidaloba.com) · [LinkedIn](https://linkedin.com/in/mistertaavetti)*
