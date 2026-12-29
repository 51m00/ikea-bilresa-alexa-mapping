# IKEA BILRESA – Amazon Alexa mapping

**Scroll-wheel (dial) model · Matter · 9 physical controls mapped**

[Italiano](docs/it.md) · [Deutsch](docs/de.md) · [Français](docs/fr.md) · [Español](docs/es.md) · [Português](docs/pt.md) · [Nederlands](docs/nl.md) · [Svenska](docs/sv.md) · [Polski](docs/pl.md) · [日本語](docs/ja.md) · [中文](docs/zh.md)

## Quick reference

One IKEA BILRESA scroll-wheel remote was paired with Amazon Alexa via Matter. Alexa displayed ten numbered remote-control entries. The following nine physical controls were identified by testing the actual remote on 2026-12-29.

| Selected group (LED) | Center press | Clockwise (up) | Counterclockwise (down) |
| --- | ---: | ---: | ---: |
| 1 | 7th | 5th | 6th |
| 2 | 9th | 1st | 4th |
| 3 | 3rd | 10th | 2nd |

Numbers refer to the **ordinal names displayed by Alexa** (e.g. "Settimo controllo remoto" in Italian), **not Matter endpoint IDs**. The 8th entry had no identified physical function in this test. Do not delete it based on this guide.

## Set up Alexa routines

1. Pair the BILRESA scroll-wheel remote with Alexa through Matter, following the product instructions.
2. Select one of the three groups on the remote. Check the corresponding LED.
3. In the Alexa app, open **More → Routines → +**. Under the trigger ("When"), select the smart home device and the corresponding numbered remote-control entry.
4. Choose a button event and a single press where available. Temporarily use a harmless action such as Alexa speaking the number of the entry.
5. Press the center once or rotate the wheel by exactly one notch in the indicated direction. Wait for the routine. Repeat to confirm.
6. Rename the entries (for example, "BILRESA G1 Center") and replace the temporary action with the desired lighting action.

Example confirmed in the Italian Alexa interface: **3rd remote → "Pulsante Sinistra" (Left button) → "Pressione singola" (Single press)** fired when the physical center was pressed with group 3 selected. Alexa's event names do not necessarily describe the physical action. The exact event submenu labels for the other eight entries were not recorded. Continuous dimming, long presses and double presses were not validated.

## Important limits

This is an independent community report from **one remote and one Alexa setup**, not a universal mapping or official IKEA/Amazon documentation. Alexa ordering may vary between installations, re-pairing, firmware and app versions (not recorded). If your numbers differ, identify your own mapping with harmless test routines before assigning real actions. Do not assume the unmapped entry is defective or unused. No automation code, pairing credentials or private device identifiers are included.

## References

- [IKEA BILRESA scroll-wheel remote manual (Italian)](https://www.ikea.com/it/it/manuals/bilresa-telecomando-bianco-smart-rotella-di-scorrimento__AA-2668729-2-2.pdf)
- [Amazon Alexa: create routines](https://digprjsurvey.amazon.com/csad/help/node/G2PYLKJN3XVZ55EQ)

The mapping is based on actual user tests, not inferred from documentation. Different results? Open an [issue](../../issues) with the app language, remote model/firmware if known, group, physical gesture, Alexa entry number and event label. Please omit Matter setup codes, device serial numbers and personal information.

Independent project; not affiliated with IKEA or Amazon.
