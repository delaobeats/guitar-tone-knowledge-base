---
title: Understanding Pedal Power Specifications
date: 2026-12-09
---

# Understanding Pedal Power Specifications

Power labels are more important than the appearance of a plug. Two adapters that fit the same jack can supply different voltages or polarities, and an incorrect adapter may damage a pedal.

## What the label means

| Specification | What to verify |
| --- | --- |
| Voltage (V) | Matches the manufacturer's specified voltage |
| Current (mA) | Supply capacity meets or exceeds the pedal's requirement |
| AC or DC | Matches the specified supply type |
| Polarity | Correct center-positive or center-negative wiring for DC |
| Plug size | Correct inner and outer dimensions |

For a regulated DC supply, a higher available current rating is generally acceptable when all other requirements match; the pedal draws the current it needs. Higher voltage is not automatically safe.

## Example

A pedal requiring 9 V DC, center negative and 300 mA should be connected only to an appropriate compatible output rated for at least 300 mA. A 9 V output with only 100 mA is insufficient. A 12 V output should not be substituted unless the manufacturer explicitly permits it.

Write each requirement on a board inventory. Do not combine power outputs or use voltage adapters unless the manufacturers explicitly support that configuration.

## Related topics

- [[power-and-cables/isolated-power|Isolated Power and Daisy Chains]]
- [[maintenance/no-signal|Troubleshooting a Missing Guitar Signal]]
- [[pedalboard-setup/planning-a-board|Planning a Pedalboard]]

## Further reading

- [Strymon — Ojai Support](https://www.strymon.net/support/ojai/) — [[references|source index]].

[Home](../index.md) · [[power-and-cables/index|Category overview]] · [[references|References]]
