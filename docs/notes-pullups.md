# Notes on the pull-up changes

Upstream uses `P0` and `P1` as plain `INPUT`s and assumes external pulldowns, so an idle paddle reads `LOW` and a pressed paddle reads `HIGH`. This branch moves the inputs to `P2` and `P0`, enables `INPUT_PULLUP`, and inverts the tests accordingly. Idle becomes `HIGH`; a press becomes `LOW`.

On the Digispark schematic, `P1` is tied to the onboard LED. That is tolerable when the input is driven hard against an external pulldown arrangement. It is less attractive when one relies on the ATtiny85's rather weak internal pull-up. `P3` and `P4` are already spoken for by USB, and `P5` is reset, so `P0` and `P2` are the sensible pair left on the board.

Everything else turned out to be rather less exciting. The documentation and images are unchanged.

Using a Digistump for this purpose is fine, though not exactly civilised. Programming it is a minor nuisance because every upload still wants the usual unplug-and-replug routine, and the available code space is rather small. A fair portion of the chip is spent implementing the USB client. Still, for this job and for the price, it is hard to complain too much, provided one can live with the slight audio delay when keying CW. **2024-10-10 YO3GND ⏚**
