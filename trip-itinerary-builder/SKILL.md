---
name: trip-itinerary-builder
description: Build a practical travel itinerary from dates, interests, budget, and constraints. Use when asked to organize a trip into realistic days with travel time and booking dependencies.
---

# trip-itinerary-builder

Create a trip plan that fits the user's pace, location, and actual dates.

## Inputs

Destination, dates, travelers, budget and currency, interests, mobility needs, starting point, lodging area, and booked commitments.

## Workflow

1. Identify fixed travel and booking times, then group activities by area and realistic travel time.
2. Choose a daily pace based on the user's preferences and leave room for meals, rest, and delays.
3. Verify current opening hours, seasonal access, transport, and ticket requirements when web access is available.
4. Show estimated costs and identify reservations or decisions that must be made before travel.
5. Return a day-by-day itinerary with optional alternatives for weather or closures.

## Decision checks

- Do not invent live schedules, prices, visa requirements, or accessibility information.
- Avoid an itinerary that relies on impossible connections or ignores stated mobility needs.
- Do not book, cancel, or pay for travel without explicit authorization.

## Output and connections

Return a dated daily itinerary, route logic, budget notes, booking checklist, and uncertainty list. Web access helps verify current details; with only supplied information, provide a provisional plan and label facts to confirm.
