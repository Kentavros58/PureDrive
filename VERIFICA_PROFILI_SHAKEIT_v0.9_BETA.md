# Verifica tecnica profili ShakeIt — v0.9 Beta

**Fonte:** `Profili ShakeIt Beta.rar` (8 esportazioni `.siprofile` SimHub).
**Verifica:** lettura delle definizioni JSON, degli effetti (anche in gruppi annidati), dello stato `IsEnabled` e delle descrizioni custom. Nessun test in gioco è stato eseguito.

## Riepilogo dei profili verificati

| Profilo | Attivi | Presenti ma disattivati | Nativi attivi | Custom attivi |
|---|---:|---:|---:|---:|
| Shakers CORE | 10 | 0 | 10 | 0 |
| Shakers FH6 BASIC | 11 | 0 | 9 | 2 |
| Shakers FH6 PREMIUM | 20 | 0 | 8 | 12 |
| Shakers PC2 BASIC | 10 | 0 | 6 | 4 |
| Shakers PC2 PREMIUM | 19 | 0 | 5 | 14 |
| Motors CORE | 4 | 1 | 3 | 1 |
| Motors FH6 | 4 | 1 | 3 | 1 |
| Motors PC2 | 4 | 1 | 3 | 1 |

## Differenze rispetto alla v0.3.38 del sito

- **FH6 PREMIUM / Speed:** assente nell’export; corretta la tabella da `?` a `—` (non incluso).
- **PC2 PREMIUM / Speed:** assente nell’export; corretta la tabella da `?` a `—` (non incluso).
- **FH6:** confermati Surface Feedback custom in BASIC/PREMIUM, Collision Impact custom e Road Impacts nativo; 11 effetti BASIC e 20 PREMIUM.
- **PC2:** confermati Wheel Slip e Wheels Lock custom nelle BASIC/PREMIUM e Road Rumble nativo; 10 effetti BASIC e 19 PREMIUM.
- **Motors:** quattro effetti attivi in ciascuno dei tre profili. Wheels Spin and Lock è presente ma disattivato: resta escluso dalla tabella pubblica.
- **Dynamic Priority Mixer:** la gestione delle priorità compare nelle formule dei due export Shakers PREMIUM. È una funzionalità e non viene contata come effetto indipendente.

## Inventario effetti attivi per export

### PureHaptics Shakers - CORE v0.9 beta

- Engine Vibration — Nativo, Attivo
- RPMs — Nativo, Attivo
- Gear Shift — Nativo, Attivo
- Wheel Slip – Throttle — Nativo, Attivo
- Wheel Slip – Brake — Nativo, Attivo
- Wheels Lock — Nativo, Attivo
- Traction Loss — Nativo, Attivo
- Road Rumble — Nativo, Attivo
- Road Impacts — Nativo, Attivo
- Speed — Nativo, Attivo

### Forza Horizon 6 - BASIC v0.9 beta

- Engine Vibration — Nativo, Attivo
- RPMs — Nativo, Attivo
- Gear Shift — Nativo, Attivo
- Wheel Slip – Throttle — Nativo, Attivo
- Wheel Slip – Brake — Nativo, Attivo
- Wheels Lock — Nativo, Attivo
- Traction Loss — Nativo, Attivo
- Surface Feedback — Custom, Attivo
- Collision Impact — Custom, Attivo
- Road Impacts — Nativo, Attivo
- Speed — Nativo, Attivo

### Forza Horizon 6 - PureHaptics FH6 v0.9 Beta

- Engine Vibration — Nativo, Attivo
- RPMs — Nativo, Attivo
- Gear Shift — Nativo, Attivo
- Engine Load Rumble — Custom, Attivo
- Neutral Free-Rev — Custom, Attivo
- Dynamic Throttle — Custom, Attivo
- Engine Braking Front — Custom, Attivo
- Engine Braking Rear — Custom, Attivo
- Brake Pressure — Custom, Attivo
- Wheels Lock — Nativo, Attivo
- Wheel Slip – Throttle — Nativo, Attivo
- Wheel Slip – Brake — Nativo, Attivo
- Traction Loss — Nativo, Attivo
- Understeer Front — Custom, Attivo
- Oversteer Rear — Custom, Attivo
- Surface Feedback — Custom, Attivo
- Asphalt Rolling Ambience — Custom, Attivo
- Road Impacts — Nativo, Attivo
- High-Speed Rush — Custom, Attivo
- Collision Impact — Custom, Attivo

### Project CARS 2 - BASIC v0.9 beta

- Engine Vibration — Nativo, Attivo
- RPMs — Nativo, Attivo
- Gear Shift — Nativo, Attivo
- Wheel Slip – Throttle — Custom, Attivo
- Wheel Slip – Brake — Custom, Attivo
- Wheels Lock — Custom, Attivo
- Traction Loss — Nativo, Attivo
- Road Rumble — Nativo, Attivo
- Collision Impact — Custom, Attivo
- Speed — Nativo, Attivo

### Project CARS 2 - PureHaptics Shakers PC2 v0.9 Beta

- Engine Vibration — Nativo, Attivo
- RPMs — Nativo, Attivo
- Gear Shift — Nativo, Attivo
- Engine Load Rumble — Custom, Attivo
- Neutral Free-Rev — Custom, Attivo
- Dynamic Throttle — Custom, Attivo
- Engine Braking Front — Custom, Attivo
- Engine Braking Rear — Custom, Attivo
- Brake Pressure — Custom, Attivo
- Wheels Lock — Custom, Attivo
- Wheel Slip – Throttle — Custom, Attivo
- Wheel Slip – Brake — Custom, Attivo
- Traction Loss — Nativo, Attivo
- Understeer Front — Custom, Attivo
- Oversteer Rear — Custom, Attivo
- Road Rumble — Nativo, Attivo
- Asphalt Rolling Ambience — Custom, Attivo
- High-Speed Rush — Custom, Attivo
- Collision Impact — Custom, Attivo

### PureHaptics Motors CORE v0.9 beta

- Gear Shift — Nativo, Attivo
- Wheels Lock — Nativo, Attivo
- Wheels Slip — Nativo, Attivo
- Wheels Spin and Lock — Nativo, Disattivato
- Handbrake — Custom, Attivo

### PureHaptics Motors FH6 v0.9 beta

- Gear Shift — Nativo, Attivo
- Wheels Lock — Nativo, Attivo
- Wheels Slip — Nativo, Attivo
- Wheels Spin and Lock — Nativo, Disattivato
- Handbrake — Custom, Attivo

### PureHaptics Motors PC2 v0.9 beta

- Gear Shift — Nativo, Attivo
- Wheels Lock — Nativo, Attivo
- Wheels Slip — Nativo, Attivo
- Wheels Spin and Lock — Nativo, Disattivato
- Handbrake — Custom, Attivo

## Tracciabilità file originali

| Export `.siprofile` | SHA-256 |
|---|---|
| Any Game - PureHaptics Shakers - CORE v0.9 beta.siprofile | `5c746286535f25cfbfe260d072f66911a2865dcb4e46965e69560a2c26f702c1` |
| Forza Horizon 6 - Forza Horizon 6 - BASIC v0.9 beta.siprofile | `31739cfea7311e5240330c2d9af167258d6e03aa4853304a4ed3abd392acddf6` |
| Forza Horizon 6 - Forza Horizon 6 - PureHaptics FH6 v0.9 Beta.siprofile | `dd6459509163d5207098b31fd3c53139a35c82154bbf056ad323e70d2870453a` |
| Project Cars 2 - Project CARS 2 - BASIC v0.9 beta.siprofile | `e9159ee15a4775d4e7eecc02e891324b360424167d1360d9a4e65ae098439897` |
| Project Cars 2 - Project CARS 2 - PureHaptics Shakers PC2 v0.9 Beta.siprofile | `98b78d400c36f3efde12ad2574a2b7b46d77191f3ec6a1411f37d9715df57238` |
| Any Game - PureHaptics Motors CORE v0.9 beta.siprofile | `b4a3489e6f270aff0da5c8d80d5119d3e015bd5cd79ced6ade936d0845890e36` |
| Forza Horizon 6 - PureHaptics Motors FH6 v0.9 beta.siprofile | `edf8edd56fbbd6e3839c0616d4f0fa0db90b4147dff79726dced0f552338be9f` |
| Project Cars 2 - PureHaptics Motors PC2 v0.9 beta.siprofile | `3c1a6c3393e61c719fa89a1cccd0a14845aa23fb8f80bf0ddf31a0af78e4990a` |

**Limite della verifica:** la presenza e l’attivazione degli effetti sono certe nei file v0.9 Beta forniti. Questo non costituisce una prova della loro resa in gioco né garantisce che una futura release mantenga identici effetti e formule.

**Distribuzione:** l’archivio originale e i profili esportati non sono inclusi nello ZIP pubblico del sito. La sezione Download rimane «In preparazione».
