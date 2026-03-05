# MEMORANDUM

**TO:** ScriptDeck Product Team  
**FROM:** Compliance & Regulatory  
**DATE:** March 5, 2026  
**RE:** FCC Requirements — Teensy 4.0-Based Finished Product (ScriptDeck)

---

## Background

The Teensy 4.0 carries its own FCC authorization as a module. That certification covers the bare board in isolation and does not extend to a finished product built around it. ScriptDeck requires its own FCC authorization before it can be legally sold in the United States.

---

## Certification Path

Because the Teensy 4.0 contains no intentional radiator (no WiFi or Bluetooth), ScriptDeck falls under **FCC Part 15 Subpart B — Unintentional Radiators**. The recommended path is **SDoC (Supplier's Declaration of Conformity)**.

| Path | Cost (Est.) | Timeline |
|------|-------------|----------|
| **SDoC** (recommended) | Lower | 4–8 weeks |
| Full FCC Certification | $5,000–$15,000 | 6–12 weeks |

Under SDoC, the manufacturer self-declares compliance backed by accredited lab test reports. No FCC ID is required, but full liability rests with the manufacturer if the device fails in the field.

---

## Labeling Requirements

The device and/or packaging must include an FCC compliance statement. If the device is too small to label directly, the statement may appear on packaging or in the user manual.

---

## Key Risk

The custom enclosure is the primary variable. Seam gaps, port openings, and material choices all affect emissions. **Pre-compliance testing before official lab testing is strongly recommended** to catch failures early.

---

## Actions Required

1. Finalize enclosure design with EMI/EMC considerations in place
2. Schedule pre-compliance testing
3. Address any failures identified
4. Proceed to official Part 15 Subpart B testing
5. Execute Supplier's Declaration of Conformity
6. Apply FCC compliance labeling before first shipment

---

*For formal regulatory guidance, consult a qualified FCC regulatory counsel or certified test laboratory.*
