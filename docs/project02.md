# Kadal Kaaval · கடல் காவல் — vision and research

> "Sea guard": a phone app that warns a fisherman, loudly and offline, before his boat
> crosses an international maritime boundary.

## The problem

Fishermen from Tamil Nadu (Rameswaram, Pamban, Nagapattinam, Pudukottai) fish the Palk Bay
and Gulf of Mannar, where the **India–Sri Lanka International Maritime Boundary Line (IMBL)**
is only a few nautical miles from shore in places. Crossing it, often unknowingly at night or
while drifting with nets out, leads to arrests, boat seizures and long detentions. Similar
problems exist on the India–Pakistan line off Gujarat (Sir Creek).

## What exists today

- **Satellite transponders (ISRO NavIC).** Tamil Nadu has rolled out transponders to its
  mechanised boats, which can show position and border warnings. They cost money, need a
  fitted device and cover mainly the larger, registered boats.
- **Handheld GPS / chart plotters.** Show position but do not know where the border is, or
  need the user to load and read charts.
- **Smaller country boats and FRP boats** often have nothing except a phone.

## The idea

Every fisherman already carries an Android phone. Its GPS works **with no internet and no
SIM**, far out at sea. Kadal Kaaval:

1. Ships the boundary as a small, versioned data file inside the app (no network needed).
2. Reads GPS in a battery-friendly foreground service.
3. Computes the distance to the line and which side the boat is on.
4. Raises a **loud alarm that ignores silent mode**, in Tamil, with clear escalation:
   _safe → caution → warning → danger → crossed_.
5. Keeps a voyage log for the owner (and, later, as evidence of where the boat really was).

No LLM, no server, no account. It must work for years in airplane mode.

## Boundary data (to be built in #10)

The IMBL is defined by two bilateral treaties, both published by the UN Division for Ocean
Affairs and the Law of the Sea (DOALOS):

- 1974 agreement on the boundary in historic waters between the two countries (Palk Strait / Palk Bay):
  `LKA-IND1974BW`.
- 1976 agreement on the maritime boundary in the Gulf of Mannar and the Bay of Bengal:
  `LKA-IND1976MB`.

The treaties list the turning points as latitude/longitude coordinates, joined by arcs of
great circles. Until #10 lands, the app ships **only a clearly labelled SYNTHETIC test border**
that must never be used at sea.

## Risks

- **Wrong data is worse than no app.** Every pack carries provenance, a version and a
  checksum; the synthetic pack is refused unless the app is in demo mode.
- **GPS loss / phone dead.** "No fix" is its own alarm state; the app never shows "safe"
  without a recent fix.
- **Android kills background apps.** Foreground service + battery-optimisation exemption,
  tested on cheap phones (#8, #12).
- **False sense of safety.** The app is a warning aid, not navigation. Stated in-app.

## Non-goals

No chat, no fish-finding, no weather (yet), no tracking by anyone except the user.
