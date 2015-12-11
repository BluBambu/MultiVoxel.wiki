This is a rough outline of what we could present. Each topic is prefixed by who should present it.

# Features

- W: Core gameplay
- K: Cooperative editing
- G: Wireframing
- K: Drop in/out client connections
- G: Model saving
- W: Animations
- K: Logging?

# Design decisions

- G: Client/server model
  - Factor out network code into server
- W: Send message vs game state
  - Scales with rate of edits and number of clients
  - Assume that model will grow much faster than above
- K: TCP and UDP APIs
  - TCP: reliable and ordered, more delay
  - UDP: unreliable, unordered, less delay
- W: Animations
