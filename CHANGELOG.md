# Changelog

## [Unreleased]

## [0.4.8] - 2027-01-01
### Changed
- Maintenance and internal updates.

## [0.4.7] - 2026-12-09
### Changed
- Maintenance and internal updates.

## [0.4.6] - 2026-12-02
### Changed
- Maintenance and internal updates.

## [0.4.5] - 2026-11-22
### Changed
- Maintenance and internal updates.

## [0.4.4] - 2026-10-12
### Changed
- Maintenance and internal updates.

## [0.4.3] - 2026-10-08
### Changed
- Maintenance and internal updates.

## [0.4.2] - 2026-10-05
### Changed
- Build and publish the Docker image from `iep-release` instead of `iep-docker`.

## [0.4.1] - 2026-07-06
### Changed
- Reworked backend (Express + MongoDB, cron-based peer crawling) with Jest tests; Node 22; reproducible npm ci builds.
- CI triggers an iep-docker rebuild after the image build (develop branch only).

### Fixed
- Keep `State` in sync with the `Peer` collection: prune orphaned `State` documents on sync/pruning and correct the `activeNodes` aggregation.

## [0.3.x and earlier]

# Release 0.3.3

# Release 0.3.2
- added readme
- refactored crawling process to recursively check for peers
- all connected peers are now stored in db, even if no peerState is available
- refactored global stats data accumulation
- refactored peer state data accumulation
- refactored geoIp data accumulation
- refactored error handling
- refactored logging/implemented logging mechanism for debug/testing/production
- refactored asynchronous functions to async/await instead of callbacks
- cronjob now running tasks sequentially to avoid overlapped processing of peers
- removed blacklist/whitelist mechanism (nodes already have blacklist functionality)
- implemented health check mechanism to flag peers as inactive when they are not returned by getPeers anymore
- implemented clean mechanism to delete peers that are inactive for a configurable amount of time

# Release 0.3.0
- dockerized project
- fix db connection
- added gitlab ci/cd config
- moved base app folder to root
- updated nodejs version
- up mongoose version
- fix geo ip lookup
- add  additional logging for debugging
- adjust browsersync to take port and public path from process env
- added ip server IP
- catch parse error when parsing node response for peerstate
- use fetch for bootnodes
- added npm dependency envsub
