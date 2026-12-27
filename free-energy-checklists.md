# Free Energy Checklists

Practical checklists from hands-on energy, SCADA and plant-lighting work.
Simulated examples are labelled as simulated. Nothing here is investment,
medical or safety advice for a specific site — verify against your own
tariffs, equipment manuals and local rules.

## 1. Solar + Battery Payback: Self-Consumption First

Before sizing a system, check:

- [ ] Your hourly load curve, not just monthly kWh — when do you actually use power?
- [ ] Self-consumption rate today, and what loads could shift into solar hours
- [ ] Peak / valley tariff spread and export price — storage earns from the spread
- [ ] Battery usable capacity, round-trip efficiency and degradation, not nameplate kWh
- [ ] Inverter and battery replacement reserve over the payback period
- [ ] Sensitivity: payback at ±20% tariff and ±15 points of self-consumption

Simulated example used in the Pin: lifting self-consumption from 60% to 85%
cut simulated payback from 6.4 to 5.6 years. Your numbers will differ —
run your own load curve through the model before buying anything.

## 2. DIY SCADA Alarm Board (ThingsBoard + Node-RED)

A hand-built alarm board pattern, simulated demo only, no device control:

- [ ] Three states only: green (normal), yellow (watch), red (act)
- [ ] Each alarm shows: value, threshold, how long it has been breached
- [ ] UPS runtime, room temperature and chilled-water temperature on one screen
- [ ] Manual confirmation before any action — the board advises, a human decides
- [ ] Alarm history kept, so repeated yellows get fixed instead of muted
- [ ] AI reads and summarises only; control stays with people

## 3. Plant Light Buying Checklist: Watts Are Not PAR

- [ ] PPFD at canopy height for your crop and growth stage, not total watts
- [ ] Spectrum matched to the crop, with the spectral chart from the maker
- [ ] Efficacy (µmol/J) at operating temperature, not at 25 °C lab conditions
- [ ] Heat load into the room and what it does to your cooling bill
- [ ] Driver quality, dimming range and warranty terms in writing
- [ ] Photoperiod and daily light integral (DLI), not just lamp count
- [ ] Sample first: measure one fixture over your own canopy before bulk orders

---

Built in the open. Templates and demos are added here as they are tested.
