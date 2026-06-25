# Protocol-Oriented Programming in Swift

Compact Swift framework that contrasts object-oriented and protocol-oriented designs through unit tests.

The goal is to make composition, protocol constraints, and behavior reuse explicit instead of hiding the idea inside a full application.

## What This Project Shows

- Protocol-oriented abstractions in `POP/POP.swift`.
- Object-oriented comparison examples under `POP/OOP-Example`.
- Unit tests for both approaches.
- A framework target that can be imported by the test target.

## Main Modules

| Path | Responsibility |
| --- | --- |
| `POP/POP.swift` | Protocol-oriented implementation |
| `POP/OOP-Example/OOP.swift` | Class/inheritance comparison |
| `POPTests/POPTest.swift` | Tests for protocol-oriented behavior |
| `POPTests/OOPTests.swift` | Tests for object-oriented behavior |

## Running

```sh
open POP.xcodeproj
```

Run the `POPTests` scheme from Xcode.

## Technical Notes

- The repo is intentionally framework-shaped so tests can focus on design behavior.
- The useful discussion is when protocols remove inheritance pressure and when they add unnecessary indirection.
- Prefer small protocols with concrete call sites over broad "manager" abstractions.

## Author

Dambert Muñoz

Email: [dmsantillana2705@gmail.com](mailto:dmsantillana2705@gmail.com)
