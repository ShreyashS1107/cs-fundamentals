# Object-Oriented Programming (OOP)

OOP organizes software around objects that combine state and behavior. These notes focus on common object-oriented ideas; exact language features vary.

## Class and object

- **Definition:** A class defines a type and its possible state and behavior; an object is a particular instance of that class.
- **Simple explanation:** A class is a design; an object is one thing made from that design.
- **Real-world example:** A `BankAccount` class describes account operations; one object represents a particular account and its balance.
- **Important points:** An object has identity and state. A class may define constructors, fields, and methods. Creating an object does not mean every object has identical state.
- **Common interview questions and answers:**
  - **Q: What is the difference between a class and an object?** A: A class defines a type; an object is a runtime instance of that type.
  - **Q: What is object state?** A: The values held by an object's fields at a given time.

## Encapsulation and abstraction

- **Definition:** Encapsulation groups state with behavior and controls access to it. Abstraction exposes essential operations while hiding implementation details.
- **Simple explanation:** Encapsulation protects how an object is changed; abstraction lets a user work with a clear interface without needing internal details.
- **Real-world example:** A payment service exposes `pay()` while keeping validation and payment-provider integration behind its interface.
- **Important points:** Access modifiers can support encapsulation. Abstraction is a design principle, not simply making fields private. A good interface communicates valid operations and constraints.
- **Common interview questions and answers:**
  - **Q: How are encapsulation and abstraction different?** A: Encapsulation controls access to state and implementation; abstraction focuses on the useful interface and hides unnecessary detail.
  - **Q: Why use encapsulation?** A: It helps enforce invariants and reduces unintended coupling to internal representation.

## Inheritance and composition

- **Definition:** Inheritance creates a subtype from a base type; composition builds behavior by having one object use or contain other objects.
- **Simple explanation:** Inheritance models an “is-a” relationship; composition often models a “has-a” relationship.
- **Real-world example:** A `SavingsAccount` may extend an account type; a `CheckoutService` can contain a `PaymentProcessor`.
- **Important points:** Inheritance can enable reuse and substitutability, but deep hierarchies increase coupling. Prefer composition when behavior can be assembled without a true subtype relationship.
- **Common interview questions and answers:**
  - **Q: When might composition be preferable to inheritance?** A: When the relationship is not a genuine subtype, or when behavior should be replaceable independently.
  - **Q: What is method overriding?** A: A subtype provides its own implementation of an inherited method, subject to the language's rules.

## Polymorphism

- **Definition:** Polymorphism allows code to use a shared interface while different concrete types provide different behavior.
- **Simple explanation:** The same operation can produce type-appropriate behavior.
- **Real-world example:** Different payment methods implement `pay()` while checkout code calls the common operation.
- **Important points:** Runtime polymorphism commonly uses subtyping and overridden methods. Some languages also support compile-time polymorphism, such as method overloading; terminology depends on the language.
- **Common interview questions and answers:**
  - **Q: What is runtime polymorphism?** A: The implementation selected for an overridden operation depends on the object's runtime type.
  - **Q: What is the benefit of polymorphism?** A: Callers can depend on a stable abstraction while implementations vary.
