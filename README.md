# Platform_RTE

**Product:** Platform_RTE, the Safe Computing Platform core / RTE of the RBC_Template workspace
(repository `Platform_RTE`). C99, MISRA C:2012, EN 50128 SIL 4 target.
**Layer:** RTE. **Assessment unit:** Platform core (part of the RTE composition, see
[../../docs/safety/CERTIFICATION_PLAN.dox](../../docs/safety/CERTIFICATION_PLAN.dox)).

## Responsibility

Platform_RTE is the only layer through which safety applications reach the OS, the network and each
other. It owns:

- **Execution:** the cyclic application manager (init, execute, shutdown, optional pre/post hooks and a
  built-in checkpoint stage) and the setup-phase lock.
- **Redundancy:** N-way voting, 2-way cross-comparison, checkpoint rendezvous, the site-role service (ONLINE/STANDBY
  negotiation between two sites, partner supervision, takeover token check, A/B role agreement, warm-standby sync;
  ADR-040) over the dual-instance negotiator, state transfer on promotion, redundancy configuration.
- **Safe state:** the single place where a transition to SAFE or REBOOT happens. Applications only
  register a cleanup handler.
- **Communication seam:** named channels and Flows over pluggable OSAdapters, checksums and the
  vital-message envelope.
- **OS abstraction (OAL):** timer, NVM, memory, task, mutex, IPC, log, reboot, netlink, platform
  and clock sync, each reached through an OSAdapter registered at startup (ADR-005), plus the optional
  FSOU output-permission seam (ADR-041, proposed; no caller yet).
- **Common utilities:** status codes, fixed-width types, checked casts, bounded strings, buffer views.

It does **not** implement any operating-system OSAdapter (Platform_OS_POSIX), any transport protocol
(Platform_Protocol_*), any railway logic (RBC_*), or any ERTMS message handling.

## Interfaces exposed to other products

Since ADR-042 the headers live in two products of their own; Platform_RTE implements them:

| Interface | Product | Consumed by | Notes |
|---|---|---|---|
| **Application API**: PI-API (`rte_flow_*`), application manager, safe state, OS services, redundancy services, channel service, redundancy configuration, state registration, log forwarders, utilities | [RTEC_Platform_Interfaces](https://github.com/rbc-poc/RTEC_Platform_Interfaces) (`rte::interfaces`) | RBC_GP, RBC_GA, RBC_SA, Platform_Protocol_* | Same include paths as before (`rte/<area>/...`). The board bring-up header `rte/bsp/rte_bsp.h` there is implemented by the adapter products, not here |
| **OSAdapter and ProtocolAdapter seams** | [Platform_SCP_BSP](https://github.com/rbc-poc/Platform_SCP_BSP) (`rte::bsp`) | Platform_OS_POSIX, Platform_Protocol_DDS, Platform_Protocol_JRU | One vtable per OAL service; the registration functions are implemented here |
| **Build stamp** | `include/rte/core/rte_core_version.h.in` (generated) | RBC_GP | `rte_core_get_version()`, `RTE_FRAMEWORK_VERSION` |
| **Platform-internal headers** | `include/rte/` (election, safechannel, safety violation, safe pointer, IPC pub/sub and request/reply stubs) | Platform_RTE, its examples | Not part of the application interface |
| **Build artifacts** | `dist/<platform>/`, CMake package `RteFramework`, Conan `rteframework/0.1.0` | all C products | Targets `rte::core` (carries `rte::interfaces`), `::oal`, `::channels`, `::appmanager`; `rte::bsp` is linked privately |

Every public function has a Doxygen block with pre-conditions, post-conditions and requirement IDs.
See [docs/DOCUMENTATION_INDEX.dox](docs/DOCUMENTATION_INDEX.dox) for the per-module guides.

## Interfaces required

RTEC_Platform_Interfaces and Platform_SCP_BSP (header-only, sibling checkouts under `platform/` by
default, their `dist/` with `-DRTE_USE_INSTALLED_INTERFACES=ON`), the C standard library and, at run
time, one registered OSAdapter per OAL service used. A build that links no OSAdapter cannot run the
services; `Platform_OS_POSIX` is the reference OSAdapter.

## Build and verify

```sh
cmake --preset debug && cmake --build --preset debug && ctest --preset debug
cmake --preset ci                        # warnings as errors
cmake --preset asan | ubsan | coverage   # sanitizers and coverage
cmake --build build --target cppcheck    # MISRA C:2012 analysis (or ./scripts/run-cppcheck.sh)
cmake --install build --prefix .         # produces dist/<platform>/ for consumers
```

Cross-compilation targets and toolchain files: [docs/CROSS_COMPILATION.dox](docs/CROSS_COMPILATION.dox)
and `platform/toolchains/`. Coding rules: [CLAUDE.md](https://github.com/rbc-poc/Platform_RTE/blob/master/CLAUDE.md). Conformance evidence:
[docs/MISRA_COMPLIANCE_REPORT.dox](docs/MISRA_COMPLIANCE_REPORT.dox),
[docs/COVERAGE_REPORT.dox](docs/COVERAGE_REPORT.dox), [docs/EN_50128_ALIGNMENT.dox](docs/EN_50128_ALIGNMENT.dox),
[docs/SAFETY_APPLICATION_CONDITIONS.dox](docs/SAFETY_APPLICATION_CONDITIONS.dox).

## Layout

```text
include/rte/<area>/<feature>/   platform-internal headers and the version stamp (public ones: ADR-042)
src/<feature>/                      implementation, built into 4 library targets (ADR-023)
tests/<feature>/                    one CTest file per feature
docs/                               guides, ADRs, requirements (SRS), safety, templates
examples/                           standalone example programs
```

## Where to read next

- Module status and feature notes: [docs/MODULES.dox](docs/MODULES.dox)
- Site role service (ONLINE/STANDBY), as built: [docs/architecture/ADR-040-site-role-service.dox](docs/architecture/ADR-040-site-role-service.dox);
  redundancy concepts: [docs/REDUNDANCY_ARCHITECTURE.dox](docs/REDUNDANCY_ARCHITECTURE.dox)
- Architecture: [docs/architecture/SYSTEM_OVERVIEW.dox](docs/architecture/SYSTEM_OVERVIEW.dox) and the ADRs
- Workspace context: [../../docs/architecture/OVERVIEW.dox](../../docs/architecture/OVERVIEW.dox)
