# Database selection

We have chosen MongoDB as a database for the project.

## Context

To develop the project, a database was required to store users' data and game state.

The database needed to store user profiles and authentication data and persist game state information between sessions.

## Alternatives Considered

MongoDB – Chosen for its native support in JavaScript/Node.js environments, flexible schema design, and active community support.

Firebase – Considered for its real-time capabilities, but less flexible for complex queries and self-hosting. It also introduces stronger vendor lock-in and less control over infrastructure compared to a self-managed database. We ended up delegating their work on the project to authentication, in case it is needed.

SQLite – Considered for its simplicity and zero-configuration setup.

## Decision

MongoDB was selected as the database system for this project.

The main reasons for this decision are:

Integration with Node.js: MongoDB works naturally with JSON-like documents

Flexible schema design: The project may evolve during development, and MongoDB allows schema changes without complex migrations.

Document-oriented model: User data and game state can be stored as structured documents, which simplifying development.

Docker-friendly deployment: MongoDB has official Docker images, which simplifies integration into the existing docker-compose setup.

## Consequences
### Positive Consequences

Faster development due to schema flexibility

Reduced complexity when mapping backend objects to database documents

Easy integration with the existing JavaScript stack

Simple local and production deployment using Docker

Good scalability options if the application grows

### Negative Consequences

Lack of strict relational constraints

More responsibility at the application level to enforce relationships

Complex relational queries would be harder to implement compared to relational databases.

Transactions are supported, but a relational database would be be more mature in highly complex transactional scenarios