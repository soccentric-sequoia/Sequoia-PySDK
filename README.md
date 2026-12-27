# Sequoia-PySDK

## Overview
Sequoia-PySDK is the Python client library (`sequoia-sdk`, imported as `sequoia_sdk`) for running Sequoia hardware tests over gRPC. It runs on Python 3.10 or later.

## How it fits
![How Sequoia-PySDK fits in](docs/diagrams/system.drawio.svg)

It calls the HalService endpoint served by Sequoia-Client, and generates its bindings from the protos in Sequoia-HAL.

## Getting started
See [Getting started](docs/getting-started.md).
Background and earlier notes: [overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
