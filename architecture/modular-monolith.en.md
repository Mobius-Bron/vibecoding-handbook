# Modular monolith

<!-- id: architecture-modular-monolith | tags: architecture, modules, deployment -->

[简体中文](modular-monolith.zh-CN.md) · [Back to index](README.md#english)

## When it applies

Use when a team wants to ship one deployable unit while keeping code and data access organized by domain.

## Example

A booking system has catalog, reservations, and reminders modules. Reservations accesses slots through the catalog's public interface. Modules interpret and write their own data, and dependency checks prevent bypassing their interfaces.

## Details

One deployable unit reduces operational complexity and couples releases and scaling. When a module needs independent delivery or scaling, assess data ownership, calls, and failure boundaries before extracting it.

See [layered architecture](../design-structures/project/layered-architecture.en.md) for organizing responsibilities inside modules.

Reference [Martin Fowler, Monolith First](https://martinfowler.com/bliki/MonolithFirst.html).
