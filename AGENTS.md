# Agent instructions

## Domain modeling and code organization

### Identify the domains first

- Before designing types, identify the domains the code touches and the
  vocabulary each one uses. A domain can be the business domain, an external
  specification or format, a framework, or the implicit model of a single
  component or function, such as parsing versus validating.
- Assign every type, module and function to exactly one domain. Its name,
  members and parameters use only that domain's concepts.

### Translate at boundaries

- Where code connects two domains, model each in its own terms and translate
  between them in code that knows both. Keep that knowledge out of the types
  on either side.
- A concept that is meaningful in one domain is opaque data in another. Pass
  it across as a value, a name or an identifier, not as a type the other
  domain must understand.
- When one domain varies along a dimension that another doesn't model, the
  translation decides how each value of that dimension maps into the other
  domain, and the receiving types take the result as data.
- The purpose an output serves doesn't belong in the model of that output.
  A type that represents a format, protocol or schema models what the
  format defines, not why it is being produced.

### Model concepts as types

- Each type, module or function owns one concept, and its interface is
  expressed in that concept's terms.
- Model each kind of thing as one type. Instances that share a structure and
  differ only in data are values of one type, configured through its
  initializer. Things with different structures are different types, even if
  they are produced together or look alike.
- A type that composes others should compose named concepts, not the
  framework's or language's primitives.
- A wrapper type should still represent the concept it wraps, as a validated
  identifier is still an identifier. Model any new concept as a separate
  type that uses the wrapped one.
- An enum is right when its cases are values of one concept that are handled
  alike. When each case selects a different structure or behavior, the cases
  are separate concepts.
- Model a new concept like its existing siblings, or change them together.

### Signs that a model is wrong

A type, module or function has likely crossed a boundary if it:

- has names, members or parameters from a domain other than its own;
- takes flags, or switches over cases, to select one caller's behavior;
- has a member for each caller or variant, where one parameterized member
  would do;
- has members unrelated to the concept its instances represent;
- imports types it has no conceptual reason to know;
- changes for one caller in ways that affect unrelated ones.

### Sharing code

- Avoiding duplication is a means to a coherent model, not a goal in itself.
  Share code only when it represents the same concept in the same domain,
  not just when it looks alike.
- Accept some repeated conversion, validation or setup at a boundary when it
  keeps each side self-contained.
- Extract shared code once it has a meaningful name, a single owner and a
  reason to change that all its users share.
- Consolidate logic that encodes the same rule or invariant immediately,
  since diverging copies are a defect.
  immediately, since diverging copies are a defect.

## Documentation

These apply to code comments, commit messages and PR descriptions:

- Describe this codebase in its own terms. Don't name other projects or their
  symbols, even when the code was ported from one.
- Use precise technical language in natural prose, as one engineer writing
  for another. Avoid both colloquialisms and terse, mechanical phrasing.

For code comments:

- Document every public symbol, and every internal symbol that will be used
  outside its own domain, such as a type in `Code/` that `Emission/` uses.
- Prefer self-documenting code to comments. If code is hard to follow,
  improve its naming or structure instead of adding a comment that repeats
  what the code already shows.
- Write a symbol's doc comment for the code that will use it. Describe its
  behavior and any invariants or constraints a caller must respect. Leave out
  implementation details that don't affect how the symbol is used.
- Omit rationale, narration and requirements: why an approach was chosen, how
  the change was made, or what the task asked for.

For PR descriptions:

- Don't restate the diff. Reviewers can read the changes themselves.
