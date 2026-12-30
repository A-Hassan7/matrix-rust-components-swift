> **This is a fork.** It distributes a build of [A-Hassan7/matrix-rust-sdk](https://github.com/A-Hassan7/matrix-rust-sdk/tree/own-unsigned-devices-26.12.17), which is the Matrix Rust SDK with one commit on top:
>
> - A sharing strategy that leaves out an unsigned device of our own user, and goes on sending.
> - Three calls: accept a device of our own user by its ID and key, clear these acceptances, and retry the messages, up to a given age, that were blocked by own devices.
>
> Releases are named after the version of Element's package they are based on, such as `26.12.17-witly.1`. Licence and notices are upstream's.

# Element's build of the Matrix Rust SDK for Swift

This repository provides a cutdown Swift Package for distributing releases of the [Matrix Rust SDK](https://github.com/matrix-org/matrix-rust-sdk) for use by Element. It only supports iOS and the iOS simulator. The official components provide documentation and support more Apple platforms. These can be found here: https://github.com/matrix-org/matrix-rust-components-swift/

Note: The versioning used for this package does not correspond in any way with the official package.

## Releasing

Whenever a new release of the underlying components is available, we need to tag a new release in this repo to make them available to Swift components. This is done with the [release script](Tools/Release/README.md) found in the Tools directory.
