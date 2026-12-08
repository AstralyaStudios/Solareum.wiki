Solareum's energy infrastructure can be customized through individual machine faces and redstone controls, allowing players to determine how Lux is distributed and how machinery operates.

***

## Wrench

The Wrench is a configuration tool used to modify machine connections and Vine Conduit networks.

### Machine Configuration

Right-click a configurable machine face with the Wrench to cycle through its available connection modes.

| Mode | Function |
|---|---|
| None | Disables energy transfer through the face. |
| Input | Allows the machine to receive Lux. |
| Output | Allows the machine to distribute Lux. |

Available configurations depend on the machine.

| Machine | Configurable Faces | Available Modes |
|---|---:|---|
| Sunflower Collector | 4 | None / Output |
| Moss Capacitor | 6 | None / Input / Output |
| Radiant Oven | 4 | None / Input |

### Conduit Configuration

The Wrench can also enable or disable individual Vine Conduit connections.

| Mode | Function |
|---|---|
| Automatic | Connects to compatible neighboring blocks. |
| Disabled | Prevents connections through the selected face. |

***

## Redstone Control

Powered machinery can be configured to respond to redstone signals through its interface.

| Mode | Behavior |
|---|---|
| Ignored | Operates regardless of redstone signals. |
| High | Operates while receiving a redstone signal. |
| Low | Operates while not receiving a redstone signal. |

Redstone control affects each machine differently.

| Machine | Controlled Function |
|---|---|
| Sunflower Collector | Lux generation |
| Moss Capacitor | Lux output |
| Radiant Oven | Smelting operation |

***

## Comparators

Sunflower Collectors, Moss Capacitors and Radiant Ovens support redstone comparators.

The comparator signal represents the amount of Lux currently stored within the machine, ranging from 0 when empty to 15 when fully charged.

> [!NOTE]
> Redstone control does not change configured machine faces or remove stored Lux.

> [!TIP]
> Combine comparators and redstone controls to automate your energy infrastructure according to its stored energy.