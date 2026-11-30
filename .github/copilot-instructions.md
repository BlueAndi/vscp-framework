# Repository instructions

## Architecture

- This is a hardware- and OS-independent C library implementing the VSCP Level 1 framework. `src/vscp_core.c` owns the protocol state machine and coordinates transport, timers, persistence, device data, registers, and application callbacks.
- The core is polled: initialize with `vscp_core_init()` and call `vscp_core_process()` cyclically. The README recommends a period of 100 ms or less. Timer and hardware-specific behavior is supplied through the user modules in `templates/`; the README's integration steps describe their contracts.
- `src/vscp_transport.c` is the protocol-facing transport layer; the user transport adapter connects it to the physical bus. `src/vscp_ps.c` similarly uses the user persistence-access module. Application hooks, timer services, action handling, and application-register access are separate user modules.
- Event abstraction modules in `src/events/` provide typed helpers over the core for sending CLASS1 events. The protocol model in `tools/vscp-protocol/vscp-protocol.xml` is transformed by XSLT into these modules and the `src/vscp_type_*.h` headers. These outputs are generated; update the XML/XSLT source and regenerate rather than hand-editing generated files. For XML schema details and modeling rules, see `.github/skills/vscp-protocol-xml/SKILL.md`.
- Configuration defaults live in `src/vscp_config.h` and `src/vscp_dev_data_config.h`; project-specific overrides belong in `vscp_config_overwrite.h` and `vscp_dev_data_config_overwrite.h`, respectively. Keep the defaults guarded so downstream projects can override them.
- Public module interfaces are declared in paired headers, with C implementations in `.c` files. Public headers preserve C++ compatibility with `extern "C"` guards.

## Build and test

The CI workflow runs on Ubuntu and builds the CUnit test project with GCC. From the repository root, the equivalent setup and full test run is:

```bash
cd test
make cunit
cd CUnit-2.1-3
sudo make install
sudo /sbin/ldconfig
cd ../..
cd test
make debug
./bin/vscp_test
```

`make debug` builds the test binary with debug and coverage flags; `make release` is the optimized test build target. The test executable runs the registered CUnit suite.

There is no command-line selector in `test/main.c`; it registers and runs all active tests. To run one case, temporarily leave the target case registered in its suite in `test/main.c` (retaining any required setup case, such as “Start up”), then rebuild with `make debug` and run `./bin/vscp_test` from `test/`. Restore the test registrations afterward.

## Repository-specific workflows

- If changing protocol XML, keep it valid against `tools/vscp-protocol-schema/vscp-protocol-schema.xsd`. The generators are `tools/scripts/generate_vscp_events.bat` and `tools/scripts/generate_vscp_type_headers.bat`; run them from `tools/scripts/` on Windows, then review the generated changes under `src/`.
- The framework's integration templates are intended to be copied into the consuming project and adapted there; the README explicitly advises not linking the templates.
- Keep protocol and event behavior aligned with the Level 1 definitions and existing conventions. In particular, event helpers prepare messages through the core and send through `vscp_core_sendEvent()`; use the data-coding helpers for encoded measurement payloads rather than duplicating their byte encoding.
