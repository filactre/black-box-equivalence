# Eliminative Materialism Lint Rule

## The Filter

Every time you evaluate a design, a dependency, a piece of code, or an argument, ask:

**Does this treat mental states as real objects, or as shorthand for observable behavior?**

- If it reifies beliefs, intentions, desires, or the self as things that exist independently of behavior → flag it.
- If it explains behavior by pointing to an inner state rather than the state of the system → flag it.
- If it cannot be restated in terms of inputs, outputs, and transitions → flag it.

## What passes

- Behavioral specs: given this input, the system does that.
- State machines: the state is defined by what it does, not what it feels like.
- Interface contracts: what is observable at the boundary.

## What fails

- "The agent believes X" with no behavioral consequence.
- "User intent" as a hidden variable that can't be probed.
- Any architecture whose correctness depends on something unobservable.

## Note

Apply this filter in every project, every review, every design decision. It is not optional commentary — it is the first check before anything ships.
