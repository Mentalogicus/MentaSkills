<!--
Template for documentation/design.md: the whole app at overview level. Replace every
<placeholder> and delete this comment. Details of a feature belong in its own specification.
-->
# <App name>: design

<One paragraph: what the app does, for whom, and the problem it solves.>

## Goals

- <What the app must make possible, one line each.>

## Users

<Who uses it, how many, and in what situations (at a desk, in a store, on the go).>

## Platforms

| Platform | Role |
| --- | --- |
| <Web> | <For example: planning at a desk; first client> |

## Architecture

<The parts (clients, server, database, outside services) and how they talk, at a glance. A
Mermaid diagram helps:>

```mermaid
flowchart LR
  Client --> Server --> Database
```

## Features

### <Feature name>

<One paragraph: what it lets the user do.> Specification: <`specifications/<feature>.md`, or
"not yet specified">.

## Version 1 and later

| In version 1 | Later |
| --- | --- |
| <Feature> | <Feature, and why it waits> |

## Build order

1. <First feature: the one specified in full now.>
2. <Next feature.>
