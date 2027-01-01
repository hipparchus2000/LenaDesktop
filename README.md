# LenaDesktop

LenaOS desktop and login, as independent components:
desktop shell, desktop apps, desktop UI and the login
screen. Rattle sources with contracts, proofs and
differential tests, extracted from LenaOS/Rattle so the
desktop releases on its own cadence and LenaOS aggregates
a pinned version (see `AGGREGATION.md`).

## Components

- `components/desktop/` — desktop shell
- `components/desktop-apps/` — desktop application set
- `components/desktop-ui/` — desktop user interface
- `components/login-screen/` — login screen

Each component carries its own README, `src/lib.rt`,
`proofs/` and differential tests.

## Licence

MIT — see `LICENSE`.
