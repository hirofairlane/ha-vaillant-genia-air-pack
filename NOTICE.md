# Attribution and acknowledgements

This repository builds on the work of two upstream maintainers. The
project would not exist without them.

## john30 — `ebusd` and `ebusd-configuration`

The eBUS daemon and the entire community-curated message-format database
are the multi-year work of **John Baier (@john30)**.

- Source: <https://github.com/john30/ebusd>
- Configurations: <https://github.com/john30/ebusd-configuration>
- Licence: GPL-3.0 (daemon), LGPL-3.0-or-later (configuration files)

The CSV files in `share/vaillant/` are derivative of `ebusd-configuration`
and are redistributed under LGPL-3.0-or-later as required. See
`share/vaillant/NOTICE.md` for per-file provenance, including the specific
upstream pull request (#330) one of the files incorporates.

## Lukas Grebe — Home Assistant add-on, eBUS hardware

**Lukas Grebe (@LukasGrebe)** packages `ebusd` as a clean, easy-to-install
Home Assistant Supervisor add-on, maintains a Vaillant-focused fork of the
configuration, **sells the eBUS adapter** that we strongly recommend over
generic USB devices, and runs an active community around eBUS+HA.

- Add-on repository: <https://github.com/LukasGrebe/ha-addons>
- Website (incl. hardware): <http://lukas.grebe.me/ref=github>
- Sponsor (PayPal): <https://www.paypal.com/paypalme/lukasgrebe>

The installation flow this repository documents (see `docs/INSTALL.md`)
assumes Lukas's add-on is installed and configured first.

## Where to direct support

If you find this pack useful, please:

1. **Star and sponsor the two upstream projects** above — they do the hard
   work; we are a thin wrapper.
2. **Buy your hardware from Lukas** rather than from random AliExpress
   listings — his adapter avoids the silent frame-corruption issues that
   produce ~80 % of the "weird parsing errors" you'll see in eBUS support
   threads.
3. **Star this repo** if you'd like to see it kept up to date, but feel
   free to skip step 3 in favour of steps 1 and 2.

## Companion project

This repo is intended to pair with the
[**AI Energy Optimizer**](https://github.com/hirofairlane/ha-energy-optimizer)
Home Assistant add-on, which can consume the sensors defined here as
machine-learning features for tariff-aware heat-pump scheduling. Both
projects are usable independently.
