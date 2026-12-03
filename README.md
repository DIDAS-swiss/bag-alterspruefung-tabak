# Industry consultation on age verification for tobacco products

**Website: <https://didas-swiss.github.io/bag-alterspruefung-tabak/>**

Workspace of the industry consultation on age verification in the sale of tobacco
products. Host organisation: Federal Office of Public Health FOPH. DIDAS
orchestrates the consultation.

Created from the template
[trust-consultation-template](https://github.com/DIDAS-swiss/trust-consultation-template)
([website](https://didas-swiss.github.io/trust-consultation-template/)).

## Take part

- Read the [participation terms](templates/participation-terms.md) and accept them
  by e-mail to the address on the [contact page](https://didas-swiss.github.io/bag-alterspruefung-tabak/contact.html).
- Questions, requirements, use cases, terms, tests and bugs: use the
  [issue forms](https://github.com/DIDAS-swiss/bag-alterspruefung-tabak/issues/new/choose).
  Do not enter confidential business information or real personal data.

## Settings of this instance

| Setting | Value |
|---|---|
| Sector | ISIC Rev. 5 / NOGA 2025 division 84, public administration; contains class 8412, public health |
| Marking | `bag-alterspruefung-tabak`: use cases outside division 84 that name this id in `contexts` |
| Scenarios | Online retail, vending machine, over-the-counter sale, online advertising, wallet |

All settings: [config/instance.yml](config/instance.yml).

## Content

| Path | Content |
|---|---|
| `config/instance.yml` | all settings of the host organisation |
| `docs/` | source of the website (GitHub Pages) |
| `templates/` | document templates in Markdown |
| `shared/` | copies from the central repositories, read-only, updated by `sync-shared.yml` |
| `contributions/` | contributions to the central repositories |

Workflows, the GitHub App and the local checks are described in the
[template README](https://github.com/DIDAS-swiss/trust-consultation-template#readme).
Roles and decision paths: [GOVERNANCE.md](GOVERNANCE.md). Contribution rules:
[CONTRIBUTING.md](CONTRIBUTING.md).
