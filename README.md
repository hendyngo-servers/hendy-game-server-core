# HENDY Game Server Core

HENDY MMORPG server source package, including the Java/Netty game server, shared binary protocol, Spring Boot player portal/API, Admin CMS, MySQL migrations, Redis integration, observability and LiveOps configuration.

## Source bundle

The complete reviewable source tree is stored at:

- source-bundles/hendy-game-server-gameplay-v2.tar.zst

The bundle expands to hendy-game-server-core/ and contains Gradle multi-module source, tests, migrations V1–V6, Docker Compose, monitoring configuration and operational documentation.

## Local development

Requirements: Java 21, Gradle 9.9.4, Docker Compose, MySQL 8.4 and Redis 8.

    zstd -d --stdout source-bundles/hendy-game-server-gameplay-v2.tar.zst | tar -xf -
    cd hendy-game-server-core
    ./gradlew --no-daemon clean test
    docker compose up -d --build

## CI and database recovery

.github/workflows/gameplay-v2-ci.yml extracts the source bundle, applies and validates migrations V1–V6 against a fresh MySQL 8.4 service, checks Redis, runs JUnit (including the MySQL journal recovery integration test), and builds the Web API and Game Server.

Migration V6 adds the durable player-state journal. Critical inventory changes append a complete immutable state envelope and update the character/inventory projection in one InnoDB transaction. Startup recovery replays a newer journal envelope before the TCP listener accepts player sessions.

## Release policy

This branch is a review candidate. Do not deploy it to production until the GitHub Actions workflow is green, a staging restart/restore drill succeeds, payment integration is verified, and the production launch checklist is signed off. The main branch is not changed by this release candidate.
