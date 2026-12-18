# Security policy

This is the hardware design of the ESP32-S3 reference board. Thank you for
reporting a security problem in it responsibly.

## Reporting a vulnerability

**Do not open a public issue, pull request or discussion for a vulnerability.**
Report it privately through GitHub's private vulnerability reporting: open the
repository's **Security** tab and choose **Report a vulnerability**. Only the
maintainers see the report, and we can discuss it, prepare a fix and publish an
advisory there before the details become public.

Please include the board revision, the part of the design (schematic sheet,
reference designator or net), what an attacker can do and with what access, how
you found or reproduced it, and any fix you suggest.

We aim to acknowledge a report within a few working days, to keep you informed
while we investigate and fix it, and to credit you in the advisory unless you
prefer otherwise. Please give us a reasonable time to release a fix before
disclosing the issue publicly.

## Scope

In scope: the design files and production files in this repository, in
particular

- anything that lets someone read or change the board's key or firmware in a way
  the firmware's documentation does not describe;
- protection circuits that do not do what the documentation says: the input
  fuse, reverse-polarity and over-voltage protection, and the level shifting
  and ESD protection of the LED outputs;
- production files (BOM, positions, Gerbers) that do not match the design.

Out of scope:

- weaknesses in the firmware, which are reported to
  [reference-board-firmware](https://github.com/shieldled/reference-board-firmware),
  and in the protocol, which are reported to
  [shieldnet-protocol](https://github.com/shieldled/shieldnet-protocol) (report
  them there the same way);
- physical access over USB to a board whose firmware is not built with flash
  encryption, Secure Boot and a locked download mode: the firmware's
  [production checklist](https://github.com/shieldled/reference-board-firmware/blob/master/docs/security.md)
  covers these;
- damage from wiring or supplies outside the documented limits.

## Supported versions

Security fixes go into the `master` branch and the next revision of the board.
