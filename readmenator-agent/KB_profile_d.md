# Subsystem: profile.d

## profile.d/70-systemd-shell-extra.sh
- Layer: utility
- Doc: shellcheck shell=sh  This file is part of systemd.  systemd is free software; you can redistribute it and/or modify it u
- Language: sh

## profile.d/80-systemd-osc-context.sh
- Layer: utility
- Doc: SPDX-License-Identifier: LGPL-2.1-or-later shellcheck shell=bash shellcheck disable=SC2016 shellcheck disable=SC1003  Th
- Language: sh
- Symbols:
  - `__systemd_osc_context_escape` (function, line 24)
  - `__systemd_osc_context_common` (function, line 34)
  - `__systemd_osc_context_precmdline` (function, line 41)
  - `__systemd_osc_context_ps0` (function, line 67)
