# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
* (Breaking) Update to the `rs-matter` split into crates: `root_handler` takes the `Matter` instance, and `startup` and `reset` take `&self`, as the handler borrows it
* Raise MSRV to 1.92, as per `rs-matter`
* Use `rs-matter`'s `utils::futures`, `utils::timers` and `utils::storage` instead of depending on `embassy-futures`, `embassy-time`, `embassy-sync` and `heapless`
  * (Breaking) `Bump` loses its raw mutex parameter and always uses `MatterRawMutex`
* (Breaking) Update to the latest rs-matter: feature `sync-mutex` is renamed to `send-sync`, and `DynBase` (now `MaybeSendSync`) is implemented by `rs-matter` for every type, so own impls of it have to be removed
* The networks store of the wireless stacks is a type parameter, `S`, after `E` - `WifiMatterStack<'a, B, E, S>`, `ThreadMatterStack<'a, B, E, S>` - by default a `WirelessNetworks` with `MAX_WIRELESS_NETWORKS` networks; it lives in `WirelessBle`, lent to the Network Commissioning handler by `run`
* (Breaking) The `Network` trait loses `Networks`, `NETWORKS` and `init_networks`; `MatterStackInteractionModel` and `MatterStackInteractionModelState` lose their networks and network controller parameters
* (Breaking) Ethernet diagnostics: `run_preex`, `PreexistingEthernet::new` and `EthernetTask::run` take an `EthDiag` (`&()` if there is nothing to report)
* Thread and Wi-Fi diagnostics: forward the MAC/MLE counters and the other new optional attributes of the operational network controller
* `InterfaceEnabled`: the operational network controller decides whether the interface can be disabled (`NetCtl::set_enabled`); it can't during BLE commissioning

## [0.3.1] - 2026-09-20
* Raise MSRV to 1.89
* Significantly reduce bump memory with `Bump::alloc_with` / `Bump::pin_alloc_with`
* Fix aliasing UB in the bump allocator reported by Miri; the bump tests now run under Miri in CI

## [0.3.0] - 2026-09-14
* (Breaking) Update to `rand_core` 0.10 / `rand_chacha` 0.10, in sync with `rs-matter`
* (Breaking) `rand::RngAdaptor` is now a *temporary* bridge between `rand_core` 0.9 and 0.10, in both directions (0.9-only TRNGs like `embassy-rp`'s into `reseeding_csprng`; `rs-matter`'s 0.10 RNG into 0.9-only consumers like `nrf-sdc`)
* (Breaking) Endpoint 0 is no longer fully owned by the stack. The user handler now provides the
  system clusters that do not depend on the operational network (Descriptor, Basic Information,
  Administrator Commissioning, Operational Credentials, Access Control, Group Key Management,
  Software Diagnostics, Time Synchronization) - `MatterStack::root_handler()` returns a chain with
  all of them - while the stack chains only Network Commissioning, General Commissioning,
  General Diagnostics and the network-type diagnostics cluster on top. This makes it possible
  to add custom clusters to Endpoint 0 (Diagnostic Logs, ICD Management, OTA, ...).
* Update to the latest rs-matter: handler chain matchers are closures now
  (`|e, c| e == LIGHT_ENDPOINT_ID && c == OnOffHandler::CLUSTER.id`)
* (Breaking) Advertise **all** IPv6 addresses of the operational network interface over mDNS,
  as the latest rs-matter does: `Mdns::run` takes `ipv6: &[Ipv6Addr]`

## [0.2.0] - 2026-08-20
* Advertise over BLE only when the comm window is open
* Update to latest rs-matter v0.3
* Default the events ringbuffers to 256 bytes each

## [0.1.0] - 2026-06-25
* Initial release
