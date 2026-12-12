# HENDY Game Server Core

HENDY MMORPG server source package, including the Java/Netty game server, shared binary protocol, Spring Boot player portal/API, Admin CMS, MySQL migrations, Redis integration, observability and LiveOps configuration.

## Source bundle

The complete Gameplay v2 source archive is stored as ordered Base64 parts under:

- source-bundles/gameplay-v2-parts/part-00.b64 ... part-15.b64

GitHub Actions reassembles these parts, decodes the Zstandard archive, and extracts the full project to hendy-game-server-core/.

## Local development

Requirements: Java 21, Gradle 9.9.4, Docker Compose, MySQL 8.4, Redis 8, and zstd.

    cat source-bundles/gameplay-v2-parts/part-*.b64 | base64 --decode | zstd -d --stdout | tar -xf -
    cd hendy-game-server-core
    ./gradlew --no-daemon clean test
    docker compose up -d --build

## CI and database recovery

.github/workflows/gameplay-v2-ci.yml reassembles the source package, applies and validates migrations V1–V6 against a fresh MySQL 8.4 service, verifies Redis, runs JUnit (including the MySQL journal recovery integration test), and builds the Web API and Game Server.

Migration V6 adds the durable player-state journal. Critical inventory changes append an immutable state envelope and update the character/inventory projection in one InnoDB transaction. Startup recovery replays a journal snapshot newer than the character projection before the TCP listener accepts player sessions.

## Release policy

This branch is a review candidate. Do not deploy it to production until GitHub Actions is green, a staging restart/restore drill succeeds, payment integration is verified, and the production launch checklist is signed off. The main branch is not changed by this release candidate.
