# Why

Many commonplace problems have been already solved many times over. They deserve a universal solution. But these are often possible only under certain circumstances, in an environment that establishes certain constraints. Such an environment will not accommodate all possible use cases, but it can be made to fit a majority of applications. In such environment we could apply a concept of [emergence](https://en.wikipedia.org/wiki/Emergence) and shift from thinking about lower level functions like data synchronisation or persistence to user features like creating a purchase order or sending a message to a friend, implementing only custom logic unique to the app. To establish the environment, we need an architecture.

The Braided Architecture will cut down the development time on features that have been developed once, by generating the code or reusing universal components. It will also aspire to enable cross-platform implementation of logic while keeping the applications native and leveraging the newest system capabilities.

# Goal

1. Have a clearly outlined architecture.
1. Have a proof-of-concept app that uses the architecture.
1. List key advantages of the architecture.

Note: The Braided Architecture does not define a specific building kit, i.e. specific components to be implemented. It provides rules for a building kit to follow. There can be many kits from different authors, likely opinionated in their own way. These build on top of the architecture. I can offer my take on it via [[Prefab Kit]] and [[Capability Kit]].

# Key Advantages

The Braided Architecture allows an application to be structured into reusable building blocks that can be utilized across multiple unrelated apps. The blocks are either generated based on configuration or are implemented as universal packages. The blocks can be combined easily akin to a building kit. The architecture reduces the amount of programming required for common features when developing an app.

# Milestones

1. Implement Domain braid in the Mind Palace app.
1. Describe the difference between Prefabs and Capabilities clearly and how they interact.
1. Connect the Domain braid to a user feature and distill common patterns.

# Design

## Application Examined

TODO…

* UI
* Logic
  * Domain logic
  * Prefabs (a.k.a. universal application logic)
  * Custom application logic
  * Capabilities

## Domain Logic

TODO…

Essentially a domain model and pure reducers that output either a new state of the model or a sequence of changes to the model.

## Prefabs and Capabilities

TODO…

Prefabs are user features adapted for reuse in a different app. They make sense from the user perspective. They usually represent a flow or an operation in the app. Examples: Authentication, payment, notifications, list with search and detail, etc.

TODO: Prefabs are logic blocks. Is providing some UI along also allowed?

Capabilities provide a specific functionality used by programmers as tools to implement user features. Examples: Persistence, networking, file I/O, networking through REST API, data synchronisation strategy, camera, logging, analytics, feature flags, etc.

## Braids

* Domain
* Features
* Prefabs
* Capabilities