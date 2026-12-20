# HRC Omega Q-base — Omega Central

Daniel Bauer · 2026-12-19T11:44:18+01:00 · Architecture draft

Welcome. The aim is a **General Science Human Repository**, an open registry and progressively populated measurement base, not a claim that complete scientific knowledge has already been established.

[Direct Note](DIRECT_NOTE.md) · Reference: `OMEGA-DIRECT-20261219-01`

## Optional Python example for OMEGA-F2

[Try the adapter](examples/hrcq/) · [See the input and output](examples/hrcq/beispiel.py) · [Contribute](CONTRIBUTING.md) · [Report a problem](https://github.com/DanielBauer-TheBoon/HRC-Omega-Q-base/issues/new)

The example joins discrete forms and checks both input projections with their residual cells. It runs locally and adds no dependency to the architecture. [V2 reference and proof register](https://github.com/DanielBauer-TheBoon/C12-HRC-Algebra-Formula-Collection/tree/main/Brueckengeometriesprache/V2).

[Zenodo · V2 · 0.2.0-alpha](https://doi.org/10.5281/zenodo.25454309) · [Cube decomposition and address checks](https://github.com/DanielBauer-TheBoon/C12-HRC-Algebra-Formula-Collection/blob/09546f4fa2551d205a359e93d47b38be193a17cb/Brueckengeometriesprache/V2/HRC-Q_V2_Anhang_Wuerfel.pdf)

### What the data check can detect

The Python adapter compares the returned cell sets and residual lists with the inputs supplied for verification. Reordering the same cells passes. In a separate test, changing one returned address from (0, 0, 0) to (0, 0, 4) failed the check. The adapter does not observe the transmission channel or identify where a discrepancy arose.

**Messgrenze.** Der Takt ordnet die Modellschritte. Für den Datenvergleich zählt, ob sich die geprüften Angaben gegenüber der Referenz ändern. Bleiben die geprüften Werte gleich, lässt sich an ihnen keine Störung ablesen. Ein abweichendes Ergebnis allein belegt weder einen Kanalfehler noch einen Eingriff.

[Technical note 01 · Rotationsbrücke und sichtbares Aufbausignal · Lean 4](https://github.com/DanielBauer-TheBoon/C12-HRC-Algebra-Formula-Collection/blob/095d645b70b2e5da8c4bfd9181235bab7e07ac19/Brueckengeometriesprache/HRCQ_TN01.lean)

### Quadral view · C12-Linse

[Open the offline example](https://github.com/DanielBauer-TheBoon/C12-HRC-Algebra-Formula-Collection/blob/main/Brueckengeometriesprache/V2/Start.html) by downloading the HTML file and expanding **Optionale Ansicht · Quadraltafel**. The four readings share a single 4 × 4 input. In the example, the sum is 26/9 and the three contrasts are −8/9, 0 and −4/9. Two different inputs produce the same readings. Keep the original cells or the reconstruction data if later operations need individual values.

Die **Innenansicht** ist die optionale C12-Linse. Sie zeigt Summe und drei Vergleiche derselben Tafel. „Closed to user“ bezeichnet hier einen möglichen Einsatz in einer zugangsbeschränkten Anwendung. Zugriffsrechte und eine gegebenenfalls benötigte Verschlüsselung liegen bei der einbindenden Anwendung. Der veröffentlichte Adapter enthält beides nicht.

This view provides neither encryption nor access control. A host application that needs either must supply it separately.

## Omega Tree

| Module | Independent role |
|---|---|
| [OMEGA-F1](MODULES/OMEGA-F1.md) | Decentralized knowledge foundation |
| [OMEGA-F2](MODULES/OMEGA-F2.md) | Data and action interfaces |
| [OMEGA-F3](MODULES/OMEGA-F3.md) | Empirical inventory |
| [OMEGA-F4](MODULES/OMEGA-F4.md) | Applicability analysis |
| [OMEGA-T](MODULES/OMEGA-T.md) | Transparency across all modules |
| [SOS](SOS.md) | Voluntary social and negotiated alternative |

## Dependencies

F1 provides traceable knowledge; F2 and F3 exchange documented inputs; F4 compares objectives, feasibility and consequences using available evidence. Results may feed back into F1 as new versioned entries. F1–F4 can be used separately; no compulsory political framework. Transparency is a necessary condition for independently auditable knowledge and SOS.

**GOS** (General Operating System) names the modular architecture goal. Universal portability is an aspiration, not a verified runtime property. **SOS** is optional. Technical neutrality does not guarantee that misuse is prevented.

## Science invitation and December audit

[Science invitation](SCIENCE_INVITATION.md) · [Research roadmap](ROADMAP.md) · [Open registry schema](OPEN_REGISTRY_SCHEMA.md)

The HRC-Q audit remains independent of the historical HRC/C12 archive and the personal directive. Standalone readiness remains BLOCKED until its applicable clean-start gate passes. Physical validity is NOT TESTED. Public participation is voluntary.

Licence of newly authored architecture documentation: CC BY-SA 4.0, subject to the source-specific licence of any referenced work.

## Independent participation paths

- **A — Science:** [Science invitation](SCIENCE_INVITATION.md) and [Research roadmap](ROADMAP.md). No adoption of the personal directive required.
- **B — Personal directive:** [Personal declaration and transmission record](05_CIVIC_PARTICIPATION/README.md).
- **C — Voluntary participation:** [Reusable template](05_CIVIC_PARTICIPATION/PUBLIC_CORRESPONDENCE_TEMPLATE.md) and [Cooperation invitation](05_CIVIC_PARTICIPATION/COOPERATION_INVITATION.md).

[Path mapping and independence](05_CIVIC_PARTICIPATION/PATH_DERIVATION.md). These paths are separate; sOS gGmbH is only a potential later operations option.
