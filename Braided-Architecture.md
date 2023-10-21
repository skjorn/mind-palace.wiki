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
   1. Define UI boundary (write basic views for the feature, define logic interface for view models, set up composable navigation — universal pattern, can be modelled cleanly, possibly supporting diagramming, can be plugged into)

# Design

## Application Examined

TODO…

* UI
  * Navigation
  * Logic interface via “view models”
* Logic
  * Domain logic
  * Prefabs (a.k.a. universal application logic)
  * Custom application logic
    * Dependency injection
  * Capabilities

## Domain Logic

Domain logic represents universal business logic that does not depend on any platform. It solves the core problem by providing an appropriate model and operations on the model. For example, for a library system, it defines a book and a reader and a loan, and then operations like borrow and return. It’s on the conceptual level and can be implemented using pen and paper, if needed. There’s no notion of network communication or database storage in the domain, just entities and processes the user can recognize, can experience directly.

The domain is relevant to any component on any platform of the application — it’s the system logic. It defines the common entities and common behavior, in other words common language, for all components to use. Ideally, it should be shared and described by the same programming language, or at least compatible languages that allow 1:1 transpilation.

Since domain logic is a description of (assumedly) unique problem the application solves, it will also be unique, creative work of an application developer. There’s nothing to generate, reuse, or automate there, without more specificity. The main challenge is to share the domain across components, for which much effort has been spent already worldwide. (Example approaches would be: Kotlin Multiplatform, logic on server, transpilation solutions…) However, for the purposes of the Braided Architecture, some constraints need to be made to the structure of the domain logic in order for the application logic to interact with it and provide some convenient building blocks. These constraints and assumptions are referred to as the Domain Braid further (or just Domain for short).

### Domain Braid

What does belong to the Domain?

Data model, operations the user interacts with that involve model entities, universal definitions like constants, templates, or traits. To draw a finer line: Let’s imagine we’re creating a new app, starting to draw on a whiteboard. No specific platform involved, no mobile, web, server… Assume we’re making a board game to prototype our app in the physical world first. We start to think what kind of tasks it should perform and describe those using user stories, use cases, requirements, or any sentence that captures what we want it to do. These are refined into flows, processes that the user can perform. These processes have to work with something, concept entities they can change. To create a shipping order, we need to define an order. To render a 2D world for a scrolling game, we need to describe a map. To apply an image filter, we need to have a concept of an image or a 2D surface, a filter, and probably some pixel mathematics. These concept entities and their relationships are the data model of the Domain. A power user of the application would understand them. They are related to the tasks the user performs or interacts with.

Now, flows usually require some user input and go through a series of state changes. Simplistically, a single state change is an operation. So gathering an input, sending it to the Domain, and getting a change is a domain operation. The Domain knows only about the domain entities (from the domain data model), so any possible change is manifested by a change in domain entities. Remember, we’re still on the whiteboard, so actions like sending a network request or storing an object somewhere make no sense here; domain operations have no notions of technical chores. They’re pure logic. An example operation would be: Data from a filled out form is sent to the Domain and an order entity is created and returned. Or an impulse to move to the right is sent to the Domain (e.g. game engine) and a new location of an avatar is calculated.

Hence determining questions are usually: Would an entity be understood by an experienced user? Does an entity make sense if you strip away infrastructure? Does an operation affect data based on the Domain data model? Is the operation isolated to the Domain data? Would the operation make sense on a completely different platform? Is a definition (e.g. constant, template, trait) relevant on any platform (e.g. age restriction for a feature)?

Answering Yes to all applicable questions indicates a good match for the Domain. Otherwise it should most probably be placed with the application logic.

The Domain shouldn’t implement any kind of data storage. Data should be passed to it as input, if needed. Its responsibility is to govern universal logic and describe universal data structure, a.k.a. model, not keeping track of specific data instances.

#### Structure

As described above, the Domain consists at least of:

* Data model
* Operations
* Definitions
  * Constants
  * Template objects
  * Traits

##### Data Model

Data model is a definition of data structures called entities, their properties, and relationships between entities. It is authored according to a project’s needs and there’s no special guidance for it related to the Domain braid. It is a one-way dependency to the application logic.

##### Operations

Operation is a pure function in concept that contains logic. It receives input and emits changes to data: `(Input) -> [Data Change]`. If you’re familiar with Redux, it’s very similar to reducers. Its result is always a sequence of instructions on how to modify the stored data entities, i.e. the state, by either creating, deleting, or updating. The result is meant to be executed at once, e.g. in a transaction. It may be tempting to split operations to smaller pieces and micromanage them by application logic, but the result always needs to be complete and meaningful on its own. For example, when creating a list, selecting the type of the list based on filled in data could be attempted to be made into an operation, but such an operation would not create a new entity. It would partially update the list entity that does not yet exist, so it would be better expressed as a trait (read below). Even conceptually, the user does not aim to just set the list type; s/he wants to create a list, which is the primary intent, the expected outcome of the operation. This is the desired level of granularity for operations.

The result is designed to be processed by a single algorithm, so the output from different operations can be combined into a single stream and handled by a universal, configurable routine. Avoid making the direct output of the Domain operations reactive, unless really dictated by the domain logic. Reactive streams introduce unnecessary complications. Most of the operations will produce a single set of changes and should be as much transparent as possible. The processing application logic downstream can then leverage the reactive programming, if needed.

###### Simple Operations

Many operations are simple creations, updates, or deletions. Normally, it would be a matter of calling a constructor or changing a value of a property, no special logic involved, but the architecture asks for a formal function for every user operation. There are reasons for that:
1. The operation generates data change instructions that are further processed in a uniform manner.
2. If more complex domain logic is introduced later, the interface is already created and the task can be a matter of updating the implementation behind it in one place.
3. Operations become explicitly transparent to programmers.

Helpers can be created to fill in most trivial, boilerplate implementations.

When thinking about simple operations and how they could look like, several important concepts arise: data model for creation, identifiable vs. non-identifiable entities.

**Data model for creation**

When an entity is created, some properties are filled in by the user or application logic and some should be generated by the Domain, like ID or creation date, for example. In principle, the application cannot supply a fully constructed entity to the Domain to just generate data change instructions. The Domain has to construct the entity, since it governs the logic on how to autofill some properties. It complicates the model somewhat, since every entity that can be created in the application also needs to define a Creation Request — yet another data structure to bundle user input for creation operation.

A simple creation operation will look like:

`(Creation Request) -> [create(Entity)]`

Creation Requests can be very similar to the associated Entities, differing in just one property, for example, or can be completely different. If they are similar, it could be cumbersome to duplicate the data structure for every entity. It is up to the project to choose a suitable strategy. Possibilities: 
- Make generated properties optional; Requests will not set them, but created Entities will have them filled in. Beware of leaking the domain logic to application logic though. It could be tempting to fill the optionals from all over the code.
- Composition; Entities could store a copy of the Request in a nested property. 
- Completely separate structures.

**Identifiable vs. non-identifiable**

Identifiable entities have a unique identifier, by which they are easy to look up. They are easy to refer to. Not all entities are identifiable though. Take a queen of hearts in two mixed decks, for example. It has a clear identity in a single deck, but combine two or more decks together and the distinction blurs. We don’t care which is which in a shuffled heap, but then it depends on how we use it.

For creation, identity shouldn’t really matter. A request comes in, a new entity comes out. Consuming code knows the context and what to do with the entity. But for updates and deletions, the code needs to know which instances to modify. There needs to be a common point of reference between Domain and application.

For identifiable entities, there’s no problem.

A simple update would look like (single entity, bulk update, sizeable bulk update via iterator respectively):

```
(Entity) -> [update(Entity)]
([Entity]) -> [update(Entity), …]
(lazy [Entity]) -> lazy [update(Entity), …]
```

A simple deletion:

```
(Entity type, ID) -> [delete(Entity type, ID)]
([(Entity type, ID)]) -> [delete(Entity type, ID), …]
(lazy [(Entity type, ID)]) -> lazy [delete(Entity type, ID), …]
```

For entities that we can’t identify easily, we need to create a temporary Entity Reference that will be identifiable for the duration of the operation. It can be backed by an index in an array or a position in data structure or an object reference… It’s an implementation detail of the application. The important thing is the references can be compared for equality and used to look up the entities they refer to unambiguously. This way we don’t need to impose further restrictions on entities themselves — they don’t need to be identifiable and they can be value types.

References capture entity type and temporary identity.

A simple update would look like (single entity, bulk update, sizeable bulk update via iterator respectively):

```
(Entity Reference, New entity value) -> [update(Entity Reference, Entity)]
([(Entity Reference, New entity value)]) -> [update(Entity Reference, Entity), …]
(lazy [(Entity Reference, New entity value)]) -> lazy [update(Entity Reference, Entity), …]
```

A simple deletion:

```
(Entity Reference) -> [delete(Entity Reference)]
([Entity Reference]) -> [delete(Entity Reference), …]
(lazy [Entity Reference]) -> lazy [delete(Entity Reference), …]
```

###### Selecting Entities by Operations

Operations described so far assumed that application specifies the entities to operate on, and indeed that is usually the case. Oftentimes the logic is some kind of data transformation. However, sometimes the logic of selecting the entities can be domain-driven too. For example, an operation could be selecting all blue dots and flipping them to red. Yet the Domain has no concept of storage. It needs to specify selection and transformation logic for the application to execute, not the result output.

Anatomy of such operations could look like this:

Create:

`() -> [create(Entity), …]`

Update:

`() -> [update(Entity type, Select predicate, Transformation)]`

Delete:

`() -> [delete(Entity type, Select predicate)]`

###### Distributed Logic

In more complex systems, the logic of a Domain operation can be distributed across components. For example, a computation can be done on a mobile client, sent to server to evaluate and update, and then post-processed back on the client. Across components the Domain can be huge, but it isn’t necessary to describe the whole of it for every component. It’s unlikely that a single component would work with every entity and perform every operation, so it’s sensible to define only what is used and/or modularise, of course.

Still, if an operation is spread over different nodes, how can we implement it in the Domain, which has no notion of nodes or network communication?

We could follow different approaches. A simpler may be to split the operation to pieces performed by the component, for which we’re defining the Domain braid. The application logic then coordinates the pieces together. A more advanced could define an abstraction over distributed actors and coordinate the operation in the Domain through an interface, without actually working with capabilities like networking directly.

This is outside of scope of the architecture. It’s up to the project to handle this facet of the Domain, as long as other constraints are honored.

###### Fully Remote Logic

There are applications that do not define any domain logic on the client. Instead, they call REST API, for example, and present the output. In that case, no operations should be defined on the client, as they are fully outsourced.

##### Definitions

Besides the model and operations, the Domain is likely to contain common definitions. These may be whatever makes sense to share across platforms and is general enough as not to entangle application (client) logic. Especially the following are recognized:

Constants — Simple type symbolic constants like numbers or strings.

Templates — Pre-defined read-only instances of complex custom types. Object constants.

Traits — Pieces of logic (usually functions or methods) that determine certain properties of data or provide an aid. Example properties could be universal sorting order or a form validator. Example aid could be a cloning method. Some traits can be defined on entities directly.

## Prefabs and Capabilities

TODO…

Prefabs are user features adapted for reuse in a different app. They make sense from the user perspective. They usually represent a flow or an operation in the app. Examples: Authentication, payment, notifications, list with search and detail, etc.

TODO: Prefabs are logic blocks that implement universal user features, tie into view models and navigation. They are primarily about business logic. UI templates can build on top of them — prototypes of views and navigation flows to be cloned and modified vs. pre-made UI with limited customization to enforce a standard.

Capabilities provide a specific functionality used by programmers as tools to implement user features. Examples: Persistence, networking, file I/O, networking through REST API, data synchronisation strategy, camera, logging, analytics, feature flags, etc.

TODO: Capabilities stack onto each other.

## Braids Summary

Project folder structure:

* Domain
* Features
* Prefabs
* Capabilities