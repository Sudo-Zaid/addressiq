<h1 align="center">AddressIQ</h1>

<p align="center">
  <b>Address intelligence for Pakistani last-mile delivery.</b><br>
  Turns landmark-based addresses written in English, Roman Urdu or Urdu into map pins, confidence radii and rider instructions.
</p>

<p align="center">
  <a href="https://addressiq.live"><img alt="Live" src="https://img.shields.io/badge/live-addressiq.live-1F3864"></a>
  <img alt="Backend" src="https://img.shields.io/badge/backend-FastAPI%20%2B%20SQLite-3776AB">
  <img alt="Frontend" src="https://img.shields.io/badge/frontend-React%20%2B%20MapLibre-61DAFB">
  <img alt="Coverage" src="https://img.shields.io/badge/coverage-Jhelum%20%7C%20Dina-E8A33D">
  <img alt="Status" src="https://img.shields.io/badge/status-active%20development-success">
</p>

---

## The problem

Pakistani addresses are not postal addresses. Most homes and shops have no number a map can resolve, so
customers describe a place the way they speak:

| What the customer writes | What a standard geocoder returns |
| --- | --- |
| `masjid ke peeche` | city centroid, or nothing |
| `Allied School ke samne, Jhelum` | the wrong school, in another city |
| `Gali 2, Machine Mohalla No. 1` | no match |
| `بینک الفلاح کے پاس` | no match |

The cost lands on the rider: a phone call for every stop, late deliveries, and parcels returned undelivered.

## The solution

AddressIQ parses these addresses against a structured map of the town and returns a decision the rider can
act on, not just a coordinate.

| Output | Meaning | Rider action |
| --- | --- | --- |
| **Found** | A single confident match | Ride to the pin |
| **Area only** | The area is known, the exact door is not | Ride to the area, then ask |
| **Call first** | Ambiguous, or nothing resolvable | Call the customer before leaving |

Every result carries a **confidence radius in metres**, so the dispatcher sees how much the pin can be trusted.

## Features

- **Batch intake.** A full day of orders is imported from one CSV, not queried address by address.
- **Multilingual parsing.** English, Roman Urdu and Urdu, including mixed-script input.
- **Structural matching.** House, gali/street, block, landmark and area are extracted and matched
  independently, so `House 9, Street 2` and `Makan 9, Gali 2` resolve to the same premise.
- **Ambiguity detection.** Two landmarks of the same name within range are flagged as *Call first* instead of
  being guessed.
- **Zones and assignment.** The shop draws zones on the map; each order is routed to the rider of its zone.
- **Rider app.** A phone page with the stop, the pin, navigation and one-tap delivery.
- **Feedback loop.** A delivery records the exact door, which improves the next order at that address.

## Coverage

Currently mapped for **Jhelum and Dina, Punjab, Pakistan**: **431 landmarks, 406 streets and 223 areas**.
Extending to another city is a data task, not a code change.

## Architecture

| Layer | Technology |
| --- | --- |
| API | Python, FastAPI, SQLite |
| Address engine | In-house parser and matcher over an OpenStreetMap-derived gazetteer. No third-party geocoding API. |
| Web | React, Vite, Tailwind CSS, React Router |
| Maps | MapLibre GL, OpenFreeMap / OpenMapTiles, OpenStreetMap data |
| Auth | Scrypt password hashing, scoped JWTs, email one-time codes |
| Hosting | Cloud VM behind a Cloudflare tunnel; static front ends on Cloudflare Pages |

## Interfaces

| Interface | URL |
| --- | --- |
| Marketing site and sign-up | https://addressiq.live |
| Dispatcher console | https://dispatcher.addressiq.live |
| Rider app | https://rider.addressiq.live |

## FAQ

**What is AddressIQ?**
A web service that resolves informal Pakistani delivery addresses into map pins with a confidence radius and
an explicit instruction for the rider.

**How does it differ from Google Maps or a commercial geocoder?**
Those expect an address the index already knows. AddressIQ is built for landmark, gali and mohalla addresses
written in Roman Urdu or Urdu, and it reports uncertainty instead of hiding it.

**Does it depend on a paid geocoding API?**
No. It runs on its own server with its own gazetteer of the town.

**What hardware does a rider need?**
Any phone with a browser. The rider app is a web page, not an installed application.

**Is the source code in this repository?**
No. This repository documents the project. The source remains private while the project is under assessment.

## Team

Final Year Project, BS Computer Science, Faculty of Computing and Information Technology (FCIT),
**University of the Punjab, Jhelum Campus**.

- Kaif Ahmad
- Muhammad Zaid - [github.com/Sudo-Zaid](https://github.com/Sudo-Zaid)
- Ans Abbas

## Note on the name

An earlier prototype of this project was hosted on PythonAnywhere and has been retired.
**https://addressiq.live is the only AddressIQ belonging to this project.** Unrelated products elsewhere use
the same name.
