![Powered Machinery](https://github.com/user-attachments/assets/53a26e0b-66a1-40ae-abed-70b60c334be3)

Powered machinery consumes Lux to perform technological operations, providing renewable alternatives to conventional fuel-powered utilities.

***

## Radiant Oven

The Radiant Oven is a Lux-powered alternative to the vanilla Furnace, capable of processing two items simultaneously without consuming conventional fuel.

### Operation

- Place the Radiant Oven near an energy source or Vine Conduit network.
- Configure an input face using a Wrench.
- Supply the Oven with Lux.
- Insert smeltable items into either of its processing slots.

The Radiant Oven supports standard Furnace recipes and automatically distributes available energy between both processing slots.

### Properties

| Property | Value |
|---|---:|
| Energy Capacity | 2,000 Lux |
| Maximum Input | 20 Lux/t |
| Maximum Consumption | 20 Lux/t |
| Energy Cost per Operation | 2,000 Lux |
| Processing Slots | 2 |
| Configurable Faces | 4 |

### Processing Speed

| Active Processing Slots | Consumption per Slot | Processing Time |
|---|---:|---:|
| One | 20 Lux/t | 5 seconds |
| Two | 10 Lux/t | 10 seconds |

Processing times assume sufficient energy is available. Both slots share the Oven's maximum energy consumption.

### Automation

The Radiant Oven supports item automation through Hoppers.

| Face | Function |
|---|---|
| Top | Ingredient insertion |
| Bottom | Output extraction |
| Horizontal Faces | No item automation |

### Interface

The Radiant Oven's interface displays:

- Currently stored Lux.
- Two independent processing slots.
- Individual processing progress.
- Energy consumption and storage information.
- Redstone control settings.
- Machine face configuration information.

***

> [!NOTE]
> The Radiant Oven retains its processing progress when insufficient Lux is available or when operation is paused through redstone control.

> [!TIP]
> Connect a [Moss Capacitor](Energy-Storage) to maintain continuous operation when renewable generation is unavailable.