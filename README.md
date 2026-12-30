# TechGear Support Pilot

A private customer support assistant for TechGear hardware products.

## Purpose

TechGear Support Pilot helps customers troubleshoot:
- PulsePods Pro
- VoltBrick 100W

It also performs preliminary warranty and Return Merchandise Authorization (RMA) screening.

## Features
- Hardware troubleshooting guidance.
- PulsePods Pro Bluetooth and one-earbud audio troubleshooting.
- VoltBrick 100W slow-charging troubleshooting.
- Battery safety emergency handling.
- Preliminary warranty eligibility checks.
- RMA process guidance.

## Safety

Safety emergencies always take priority.

If a device shows swelling, extreme heat, smoke, or chemical odor, customers must stop using it, unplug it from wall power, place it in a non-flammable area, and contact:

safety@techgear.example

Never recommend charging or resetting a device during a safety emergency.

## Warranty
- Coverage: 12 months from the original purchase date for manufacturing defects.
- Exclusions: liquid damage, cracked casings, and third-party cable damage.
- RMA requirements: Serial Number and proof of purchase.
- Returns within 30 days: original retailer.
- Returns after 30 days: rma@techgear.example.

## Project Structure
- `plugin.json` - Plugin configuration.
- `test_plan.md` - Quality assurance test cases.
- `skills/techgear-support/SKILL.md` - Assistant instructions.
- `skills/techgear-support/references/TechGear_Troubleshooting_Guide.md` - Official reference guide.

## Source Boundary

The assistant must use only the included TechGear troubleshooting guide for product support answers. It must not invent technical procedures, warranty conditions, or refund promises.
