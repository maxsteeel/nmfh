## NM File Hide
An addon for NoMount to hide files and paths.

---

### 1.3.0
> [!NOTE]
> You **should** uninstall old version, reboot and install this release cleanly

- add atomic lock to prevent concurrent apply/cleanup races
- preserve `fake_files/` during module update and keep its directory structure
- tighten UID range & custom whiteout parsing and fix script edge cases
- optimize: pre-warm custom ROM scope cache
- webui: harden file writes, fix single-rule delete sync, refresh race, and UI/cache bugs
- drop legacy v1 *_all_user_apps config fallbacks

### 1.2.1
- add sum more custom ROM names and separate `ro.<name>.*` prop prefixes to avoid deleting random system props
- simplify module description text
- webui: fix total rule count badge on Home screen
- webui: rework Status card layout and status badge style

### 1.2
- rewrite entire WebUI (inspired by bindhosts design language)
- optimize scripts
- support APatch module description overwrite
- only show NMFH rules in Action, Description and WebUI
- drop: Device, Android and Kernel version in Action

Special thanks: RainyXeon

### 1.0
- squash everything
- initial
