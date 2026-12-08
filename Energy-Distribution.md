![Energy Distribution](https://github.com/user-attachments/assets/bb2d4e03-2651-4d67-8833-f240b98abfaf)

Energy distribution allows Lux to travel between generators, storage blocks and powered machinery, creating interconnected technological infrastructure.

***

## Vine Conduit

Vine Conduits are living transmission lines that distribute Lux between compatible machines without energy loss.

### Operation

- Place Vine Conduits between compatible machines.
- Configure the corresponding machine faces using a Wrench.
- Conduits automatically connect to neighboring conduits and compatible machine faces.
- Use the Wrench to enable or disable individual conduit connections.

Vine Conduits change their appearance while actively transferring Lux.

### Properties

| Property | Value |
|---|---|
| Network Throughput | 400 Lux/t |
| Energy Loss | None |
| Internal Storage | None |
| Connection Modes | Automatic / Disabled |

### Energy Distribution

Lux is distributed throughout connected networks according to the following priorities:

1. Generators supply powered machinery.
2. Surplus energy is stored in compatible storage blocks.
3. Stored energy supplies machinery when generation is insufficient.

When multiple machines require Lux, the network distributes available energy fairly between them.

***

> [!IMPORTANT]
> The throughput limit applies to the entire connected network rather than each individual Vine Conduit.

> [!NOTE]
> Vine Conduits do not store Lux. Energy must be supplied by a generator or storage block.

> [!TIP]
> Use the [Wrench](Machine-Configuration) to separate neighboring networks without removing conduits.