

> [!WARNING]
> **Not production ready.** Ratchet Relay is under heavy development. The wire protocol, client API,
> configuration and on-disk formats can change between versions. Do not use it for data you cannot lose.

## About

Ratchet Relay lets applications publish messages the same way they write to a database: several
messages go out in one transaction, and consumers see the whole set or none of it. It can also join
a two-phase commit with your database, so an event goes out only if the row that caused it was saved.

Messages are stored in an append-only log, but consumers don't poll it. The broker pushes messages
to each subscriber and tracks their position and acknowledgments on the server, so a consumer can
restart or move to another machine and pick up where it left off.

## The project

### Server

The broker is a single C binary with a single config file.

- **Clustering:** nodes replicate the log with Raft. If a leader fails, the cluster elects a new
  one. Nodes can join or leave a running cluster.
- **Data groups:** topics are organized into groups, and each group has its own leader and log.
  Write load spreads across the cluster instead of landing on one node.
- **Security:** clients and nodes connect over mutual TLS. Access is controlled per topic with
  ACL rules, and stored data is encrypted.
- **Extensions:** plug-ins can inspect a publish and reject it, for example to enforce a schema.

<a href="https://github.com/ratchet-relay/ratchet-server"><img alt="ratchet-server on GitHub" src="https://img.shields.io/badge/GitHub-ratchet--server-F5A524?style=for-the-badge&logo=github&logoColor=white&labelColor=1F232B"></a>

<a href="https://github.com/ratchet-relay/ratchet-server/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/ratchet-relay/ratchet-server/actions/workflows/ci.yml/badge.svg?event=merge_group"></a>
<a href="https://github.com/ratchet-relay/ratchet-server/actions/workflows/flake-hunt.yml"><img alt="Nightly tests" src="https://github.com/ratchet-relay/ratchet-server/actions/workflows/flake-hunt.yml/badge.svg?branch=main"></a>
<a href="https://github.com/ratchet-relay/ratchet-server/actions/workflows/real-clock.yml"><img alt="Real clock tests" src="https://github.com/ratchet-relay/ratchet-server/actions/workflows/real-clock.yml/badge.svg?branch=main"></a>

### Web console

A shared web app for teams that run Ratchet Relay clusters. Everyone signs in as themselves, and
every action runs under that person's own cluster permissions, with no shared admin account. It
manages topics, ACLs, groups and nodes, and keeps an audit log of every change.

<a href="https://github.com/ratchet-relay/ratchet-ui"><img alt="ratchet-ui on GitHub" src="https://img.shields.io/badge/GitHub-ratchet--ui-F5A524?style=for-the-badge&logo=github&logoColor=white&labelColor=1F232B"></a>

<a href="https://github.com/ratchet-relay/ratchet-ui/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/ratchet-relay/ratchet-ui/actions/workflows/ci.yml/badge.svg?branch=main"></a>

### SDKs

#### Java

The Java SDK is a pure Java client for Java 17 and later, with no native dependencies. It covers
transactional publishing, subscriptions and cluster administration, and includes Spring Boot
support so a listener is a single annotation.

<a href="https://github.com/ratchet-relay/ratchet-sdk-java"><img alt="ratchet-sdk-java on GitHub" src="https://img.shields.io/badge/GitHub-ratchet--sdk--java-F5A524?style=for-the-badge&logo=github&logoColor=white&labelColor=1F232B"></a>

<a href="https://github.com/ratchet-relay/ratchet-sdk-java/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/ratchet-relay/ratchet-sdk-java/actions/workflows/ci.yml/badge.svg?branch=main"></a>
<a href="https://github.com/ratchet-relay/ratchet-sdk-java/actions/workflows/server-compatibility.yml"><img alt="Ratchet server compatibility" src="https://github.com/ratchet-relay/ratchet-sdk-java/actions/workflows/server-compatibility.yml/badge.svg"></a>

#### PHP

The PHP extension is a C extension for PHP 8.3 and later on Linux and macOS, built on the server's
own client library. It covers publishing and the administration of topics and ACLs, and keeps its
connection open between requests. Transactions and subscriptions are not built yet.

<a href="https://github.com/ratchet-relay/ratchet-php-extension"><img alt="ratchet-php-extension on GitHub" src="https://img.shields.io/badge/GitHub-ratchet--php--extension-F5A524?style=for-the-badge&logo=github&logoColor=white&labelColor=1F232B"></a>

<a href="https://github.com/ratchet-relay/ratchet-php-extension/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/ratchet-relay/ratchet-php-extension/actions/workflows/ci.yml/badge.svg?branch=main"></a>
<a href="https://github.com/ratchet-relay/ratchet-php-extension/actions/workflows/server-compatibility.yml"><img alt="Ratchet server compatibility" src="https://github.com/ratchet-relay/ratchet-php-extension/actions/workflows/server-compatibility.yml/badge.svg"></a>

#### Python

The Python SDK is a typed client for Python 3.10 and later on Linux and macOS, built on the server's
own client library through `ctypes`, with no other dependencies. Its blocking API is safe to share
between threads. It covers publishing so far; topics, ACLs, subscriptions and asyncio come next.

<a href="https://github.com/ratchet-relay/ratchet-sdk-python"><img alt="ratchet-sdk-python on GitHub" src="https://img.shields.io/badge/GitHub-ratchet--sdk--python-F5A524?style=for-the-badge&logo=github&logoColor=white&labelColor=1F232B"></a>

<a href="https://github.com/ratchet-relay/ratchet-sdk-python/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/ratchet-relay/ratchet-sdk-python/actions/workflows/ci.yml/badge.svg?branch=main"></a>
<a href="https://github.com/ratchet-relay/ratchet-sdk-python/actions/workflows/server-compatibility.yml"><img alt="Ratchet server compatibility" src="https://github.com/ratchet-relay/ratchet-sdk-python/actions/workflows/server-compatibility.yml/badge.svg"></a>

#### Go

Coming soon.

## License

The server and web console are licensed under AGPL-3.0. The client libraries and SDKs are licensed
under Apache-2.0, so applications that use them can be under any license. Details are in the
server's [LICENSING.md](https://github.com/ratchet-relay/ratchet-server/blob/main/LICENSING.md).

## Contributing

Contributions are welcome and require a signed CLA. See
[CONTRIBUTING.md](https://github.com/ratchet-relay/ratchet-server/blob/main/CONTRIBUTING.md).
