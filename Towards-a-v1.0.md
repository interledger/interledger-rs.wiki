Originally from [#557](https://github.com/interledger-rs/interledger-rs/issues/557)

# Possible Tasks
Items that should be discussed whether we should do right now.

- Codebase
  - TODOs
    - https://github.com/interledger-rs/interledger-rs/blob/master/crates/ilp-cli/src/interpreter.rs#L297
  - Relax our traits [#590](https://github.com/interledger-rs/interledger-rs/issues/590)
  - change some `pub` items to `pub(crate)`
  - HTTP APIs [#128](https://github.com/interledger-rs/interledger-rs/issues/128) [#320](https://github.com/interledger-rs/interledger-rs/issues/320)
  - gRPC version of APIs [#418](https://github.com/interledger-rs/interledger-rs/issues/418)
  - Decide whether to keep interledger_service::{IncomingService,OutgoingService} or switch to tower [#434](https://github.com/interledger-rs/interledger-rs/issues/434)
  - Ideally, decouple services from a specific future executor (would require a standardized task::spawn, as described in this blog post)
  - Possibly rethink what to do with the grab bag that is interledger_service_util / where to put small services or how to combine them
  - Improve error handlings [#317](https://github.com/interledger-rs/interledger-rs/issues/317) [#354](https://github.com/interledger-rs/interledger-rs/issues/354)
  - Horizontally scalable node [#297](https://github.com/interledger-rs/interledger-rs/issues/297) [#40](https://github.com/interledger-rs/interledger-rs/issues/40)
  - Exchange rate problem [#256](https://github.com/interledger-rs/interledger-rs/issues/256) [#273](https://github.com/interledger-rs/interledger-rs/issues/273)
  - Consider renaming settlement related variables [#120](https://github.com/interledger-rs/interledger-rs/issues/120)
  - Support OPay
  - Crash recovery [#176](https://github.com/interledger-rs/interledger-rs/issues/176)
  - Stabilize Protocols
    - Stream [#513](https://github.com/interledger-rs/interledger-rs/issues/513) [#467](https://github.com/interledger-rs/interledger-rs/issues/467) [#315](https://github.com/interledger-rs/interledger-rs/issues/315) [#154](https://github.com/interledger-rs/interledger-rs/issues/154) [#68](https://github.com/interledger-rs/interledger-rs/issues/68) [#50](https://github.com/interledger-rs/interledger-rs/issues/50) [#44](https://github.com/interledger-rs/interledger-rs/issues/44)
    - BTP [#363](https://github.com/interledger-rs/interledger-rs/issues/363)
    - CCP [#322](https://github.com/interledger-rs/interledger-rs/issues/322)
- GUI
  - Node management GUI
- Documents
  - per-argument docs
  - Decide the methodology of providing docs (rust-doc, website, or both)
  - Document balances and how to configure settlement parameters [#593](https://github.com/interledger-rs/interledger-rs/issues/593)
- Tests
  - Performance tests [#549](https://github.com/interledger-rs/interledger-rs/issues/549) [#87](https://github.com/interledger-rs/interledger-rs/issues/87)

# Tasks
The following should be items that we have agreed with (What we'll do).

## User-facing Matters
API, configs, etc that the actual end-users would face to:
* [ ] Stabilize HTTP API [#364](https://github.com/interledger-rs/interledger-rs/issues/364)
* [ ] Stabilize config options [#425](https://github.com/interledger-rs/interledger-rs/issues/425)
* [ ] Thorough testing to ensure no major bugs or performance issues
* [ ] Stabilize log format and ensure we have enough [#522](https://github.com/interledger-rs/interledger-rs/issues/522)
* [ ] Stable support for 1+ databases / stores
* [ ] More documentation (maybe [#240](https://github.com/interledger-rs/interledger-rs/issues/240) or [#378](https://github.com/interledger-rs/interledger-rs/issues/378))
  * [ ] Document all the public items in the codebase
  * [ ] Document for DockerHub [#424](https://github.com/interledger-rs/interledger-rs/issues/424)
* [ ] Ensure the interoperability with the other connectors (JS/Java).

## Codebase
Known-issues, structure that might need to be refactored, etc:

* [ ] API reviews for `pub` items
* [ ] Refactoring
  * [ ] Refactor the crate hierarchy [#325](https://github.com/interledger-rs/interledger-rs/issues/325)
  * [ ] Switch to futures 0.3 and async / await (#142, #85)
* [ ] Stabilize protocol implementations
  * [ ] SPSP
  * [ ] STREAM
  * [ ] CCP
  * [ ] BTP [#356](https://github.com/interledger-rs/interledger-rs/issues/356)
  * [ ] ILP
* [ ] Do stocktaking of TODOs in the codebase

# Ordering
TBD, considering the dependency.

- Make the list exhaustive
  - Do stocktaking of TODOs in the codebase
  - Check all the issues
- Discuss what needs to be done
- Decide the order
  - Refactor the crate hierarchy
  - Feature 0.3
  - etc

# Board
https://github.com/interledger-rs/interledger-rs/projects/4
