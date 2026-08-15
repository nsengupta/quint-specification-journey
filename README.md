# Quint — Aha Moments

Quint specifications from my exploration of executable formal specification and model checking.

I am using Quint to revisit ideas I have worked with for many years: state machines, transitions, invariants, synchronous behaviour and non-determinism.

The accompanying blog is the story of what I discovered along the way: **[Quint — Aha Moments](BLOG_LINK)**

## What's here

The `.qnt` files are the actual specifications behind the examples in the blog.

They follow my progression through the exercises rather than forming a conventional Quint tutorial. Each specification is deliberately small enough to explore, run and modify.

### Specifications

| Specification                          | Focus                          |
| -------------------------------------- | ------------------------------ |
| `traffic_light.qnt`                    | State transitions              |
| `door_and_lock.qnt`                    | Guards and invariants          |
| `bank_transaction.qnt`                 | Explicitly preserving state    |
| `send_and_deliver.qnt`                 | Asynchrony and non-determinism |

## Running the specifications

I am using Quint `0.32.0`.

For example:

```bash
quint run traffic_light.qnt
```

To run with an invariant:

```
quint run door_and_lock.qnt --invariant door_is_stable
```

The specifications are intended to be read together with the blog,  but they are executable on their own.

## Beyond these exercises

This repository captures a milestone in a longer exploration of formal specification and model checking.

The work continues.