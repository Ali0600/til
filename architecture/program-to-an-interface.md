# Program to an interface, not an implementation

Depend on a *contract* (an interface), not on a concrete class. Write two or more implementations
of that contract, and have the rest of the code hold only the interface. Now you can swap one
implementation for another — or add a brand-new one — and **nothing that uses it has to change**.
The interface is the "seam": the one place variation is allowed to happen, so it doesn't leak
everywhere else.

The vocabulary, sharpest-first:
- **Strategy pattern** (Gang of Four) — a family of interchangeable implementations behind one
  interface, chosen at runtime. This is the specific pattern name.
- **Open/Closed Principle** (SOLID) — open for *extension* (add an implementation), closed for
  *modification* (don't touch the callers). This is the payoff.
- **Dependency Inversion Principle** (SOLID) — high-level code depends on the abstraction; the
  low-level detail plugs into it, not the other way round.
- **Ports & Adapters / Hexagonal Architecture** — the interface is a "port"; each implementation
  is an "adapter" to a specific technology. Same idea as swappable DB drivers or cloud providers.
- **Adapter pattern** — when one implementation exists to wrap a third-party API into your contract.

**Why it came up:** Waystone (a Three.js game) drew its hero with a hand-built procedural skeleton,
and I wanted to trial a downloadable rigged 3D model instead. I defined one interface —
`IHeroCharacter` (`setLocomotion` / `playAction` / `update`) — and made both the procedural driver
and a new GLB-model driver (over Three.js's `AnimationMixer`) implement it. The consumer just
*picks* one at startup and delegates to the interface. Adding the whole GLB rendering backend — and
later swapping one CC0 model for a different one — touched **zero** lines of game logic: a new file
plus a small clip-name map.

**Takeaway:** when you have (or expect) 2+ interchangeable ways to do one job — render a character,
store a file, send a payment, talk to a DB — put an interface between the *what* and the *how*, and
make callers depend on the interface. The next implementation becomes a new file, not a refactor.
(Caveat: don't abstract a *single* implementation on spec — the seam earns its keep when the second
one actually shows up; a premature interface is just YAGNI with extra indirection.)
