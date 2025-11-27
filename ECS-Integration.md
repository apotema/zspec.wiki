# ECS Integration with zig-ecs

ZSpec provides comprehensive integration with [zig-ecs](https://github.com/prime31/zig-ecs) to make testing Entity Component Systems easier and more expressive using factories.

## Table of Contents

- [Installation](#installation)
- [Quick Start](#quick-start)
- [Core Concepts](#core-concepts)
- [API Reference](#api-reference)
- [Patterns](#patterns)
- [Examples](#examples)

## Installation

Add both ZSpec and zig-ecs to your `build.zig.zon`:

```zig
.dependencies = .{
    .zspec = .{
        .url = "https://github.com/apotema/zspec/archive/refs/heads/main.tar.gz",
        .hash = "...",
    },
    .ecs = .{
        .url = "https://github.com/prime31/zig-ecs/archive/refs/heads/master.tar.gz",
        .hash = "...",
    },
},
```

In your test file:

```zig
const zspec = @import("zspec");
const ecs = @import("zig-ecs");
const ECS = zspec.ECS;
const Factory = zspec.Factory;
```

## Quick Start

### Define Component Factories

```zig
const Position = struct {
    x: f32,
    y: f32,
};

const Health = struct {
    current: i32,
    max: i32,
};

const PositionFactory = Factory.define(Position, .{
    .x = 0.0,
    .y = 0.0,
});

const HealthFactory = Factory.define(Health, .{
    .current = 100,
    .max = 100,
});
```

### Basic Test Setup

```zig
pub const GameTests = struct {
    var registry: *ecs.Registry = undefined;

    test "tests:before" {
        Factory.resetSequences();
        registry = ECS.createRegistry(ecs.Registry);
    }

    test "tests:after" {
        ECS.destroyRegistry(registry);
    }

    test "creates entity with components" {
        const entity = ECS.createEntity(registry, .{
            .position = PositionFactory.build(.{ .x = 10.0 }),
            .health = HealthFactory.build(.{}),
        });

        // Your test assertions here
    }
};
```

## Core Concepts

### Registry Management

ZSpec provides helpers to manage the ECS registry lifecycle:

- **`ECS.createRegistry(T)`** - Creates and initializes a registry (uses `std.testing.allocator`)
- **`ECS.destroyRegistry(reg)`** - Cleans up and destroys the registry
- **`ECS.createRegistryWith(T, alloc)`** - Create with custom allocator
- **`ECS.destroyRegistryWith(reg, alloc)`** - Destroy with custom allocator

### Entity Creation

Create entities with factory-generated components:

```zig
// Single entity
const player = ECS.createEntity(registry, .{
    .position = PositionFactory.build(.{}),
    .velocity = VelocityFactory.build(.{ .dx = 5.0 }),
    .health = HealthFactory.build(.{}),
});

// Batch creation
const enemies = ECS.createEntities(registry, 10, .{
    .position = PositionFactory.build(.{}),
    .health = HealthFactory.build(.{}),
});
defer std.testing.allocator.free(enemies);
```

### Component Factories

Wrap factories for component-specific operations:

```zig
const PositionComponent = ECS.ComponentFactory(Position, PositionFactory);

// Build component data
const pos = PositionComponent.build(.{ .x = 10.0 });

// Attach to existing entity
PositionComponent.attach(registry, entity, .{ .x = 10.0 });

// Create entity with this component
const entity = PositionComponent.createEntityWith(registry, .{ .x = 5.0 });

// Batch create
const entities = PositionComponent.createEntitiesWith(registry, 5, .{});
defer std.testing.allocator.free(entities);
```

## API Reference

### Registry Functions

#### `createRegistry(comptime RegistryType: type) *RegistryType`
Creates a new registry instance using `std.testing.allocator`.

#### `destroyRegistry(registry: anytype) void`
Deinitializes and destroys the registry.

#### `createRegistryWith(comptime RegistryType: type, allocator: Allocator) *RegistryType`
Creates a registry with a custom allocator.

#### `destroyRegistryWith(registry: anytype, allocator: Allocator) void`
Destroys a registry created with a custom allocator.

### Entity Functions

#### `createEntity(registry: anytype, components: anytype) u32`
Creates a single entity with the specified components.

**Parameters:**
- `registry` - The ECS registry
- `components` - Anonymous struct with component field names and data

**Returns:** Entity ID

**Example:**
```zig
const entity = ECS.createEntity(registry, .{
    .position = Position{ .x = 0.0, .y = 0.0 },
    .health = Health{ .current = 100, .max = 100 },
});
```

#### `createEntities(registry: anytype, count: usize, components: anytype) []u32`
Creates multiple entities with the same component configuration.

**Parameters:**
- `registry` - The ECS registry
- `count` - Number of entities to create
- `components` - Anonymous struct with component data

**Returns:** Slice of entity IDs (must be freed)

#### `createEntitiesUnique(registry: anytype, count: usize, comptime Builder: type) []u32`
Creates multiple entities with unique component values (useful for sequences).

**Parameters:**
- `registry` - The ECS registry
- `count` - Number of entities to create
- `Builder` - Type with a `build()` function that returns components

**Example:**
```zig
const EntityBuilder = struct {
    pub fn build() @TypeOf(.{
        .id = IdFactory.build(.{}),
        .position = PositionFactory.build(.{}),
    }) {
        return .{
            .id = IdFactory.build(.{}),  // Uses sequence
            .position = PositionFactory.build(.{}),
        };
    }
};

const entities = ECS.createEntitiesUnique(registry, 10, EntityBuilder);
defer std.testing.allocator.free(entities);
```

### ComponentFactory Functions

#### `ComponentFactory(comptime ComponentType: type, comptime Factory: type)`
Creates a wrapper around a factory for component-specific operations.

**Methods:**
- `build(overrides)` - Build component data
- `buildWith(allocator, overrides)` - Build with custom allocator
- `attach(registry, entity, overrides)` - Attach to existing entity
- `attachWith(registry, entity, allocator, overrides)` - Attach with custom allocator
- `createEntityWith(registry, overrides)` - Create new entity with component
- `createEntitiesWith(registry, count, overrides)` - Create multiple entities

## Patterns

### Pattern 1: Registry in before/after Hooks

```zig
pub const MyTests = struct {
    var registry: *ecs.Registry = undefined;

    test "tests:before" {
        Factory.resetSequences();
        registry = ECS.createRegistry(ecs.Registry);
    }

    test "tests:after" {
        ECS.destroyRegistry(registry);
    }

    test "my test" {
        const entity = ECS.createEntity(registry, .{
            .position = PositionFactory.build(.{}),
        });
    }
};
```

### Pattern 2: Let-based Memoized Registry

```zig
pub const MyTests = struct {
    fn createTestRegistry() *ecs.Registry {
        return ECS.createRegistry(ecs.Registry);
    }

    const registry = zspec.Let(*ecs.Registry, createTestRegistry);

    test "tests:after" {
        ECS.destroyRegistry(registry.get());
        registry.reset();
    }

    test "my test" {
        const entity = ECS.createEntity(registry.get(), .{
            .position = PositionFactory.build(.{}),
        });
    }
};
```

### Pattern 3: Factory Traits for Entity Archetypes

```zig
// Base factory
const UnitFactory = Factory.define(Unit, .{
    .health = 100,
    .damage = 10,
    .speed = 1.0,
});

// Archetypes using traits
const WarriorFactory = UnitFactory.trait(.{
    .health = 150,
    .damage = 20,
});

const RogueFactory = UnitFactory.trait(.{
    .health = 80,
    .speed = 2.0,
});

// Use in tests
test "warrior archetype" {
    const warrior = ECS.createEntity(registry, .{
        .unit = WarriorFactory.build(.{}),
        .position = PositionFactory.build(.{}),
    });
}
```

### Pattern 4: Batch Entity Creation with Unique IDs

```zig
const EntityIdFactory = Factory.define(EntityId, .{
    .id = Factory.sequence(u32),
});

const EntityBuilder = struct {
    pub fn build() @TypeOf(.{
        .id = EntityIdFactory.build(.{}),
        .position = PositionFactory.build(.{}),
    }) {
        return .{
            .id = EntityIdFactory.build(.{}),
            .position = PositionFactory.build(.{}),
        };
    }
};

test "create many entities with unique IDs" {
    const entities = ECS.createEntitiesUnique(registry, 100, EntityBuilder);
    defer std.testing.allocator.free(entities);

    // Each entity has a unique sequential ID
}
```

### Pattern 5: Arena Allocator for sequenceFmt

When using `Factory.sequenceFmt()`, use an arena allocator to avoid memory leaks:

```zig
pub const MyTests = struct {
    var registry: *ecs.Registry = undefined;
    var arena: std.heap.ArenaAllocator = undefined;
    var test_alloc: std.mem.Allocator = undefined;

    test "tests:before" {
        Factory.resetSequences();
        arena = std.heap.ArenaAllocator.init(std.heap.page_allocator);
        test_alloc = arena.allocator();
        registry = ECS.createRegistryWith(ecs.Registry, test_alloc);
    }

    test "tests:after" {
        ECS.destroyRegistryWith(registry, test_alloc);
        arena.deinit();
    }

    test "entities with formatted names" {
        const NameFactory = Factory.define(Name, .{
            .value = Factory.sequenceFmt("Entity-{d}"),
        });

        const entity = ECS.createEntity(registry, .{
            .name = NameFactory.buildWith(test_alloc, .{}),
        });
    }
};
```

## Examples

### Complete Game Entity Test Suite

```zig
const std = @import("std");
const zspec = @import("zspec");
const ecs = @import("zig-ecs");
const expect = zspec.expect;
const Factory = zspec.Factory;
const ECS = zspec.ECS;

test {
    zspec.runAll(@This());
}

// Components
const Position = struct { x: f32, y: f32 };
const Velocity = struct { dx: f32, dy: f32 };
const Health = struct { current: i32, max: i32 };
const Tag = struct { name: []const u8 };

// Factories
const PositionFactory = Factory.define(Position, .{ .x = 0.0, .y = 0.0 });
const VelocityFactory = Factory.define(Velocity, .{ .dx = 0.0, .dy = 0.0 });
const HealthFactory = Factory.define(Health, .{ .current = 100, .max = 100 });

// Archetypes
const PlayerPositionFactory = PositionFactory.trait(.{ .x = 0.0, .y = 0.0 });
const EnemyPositionFactory = PositionFactory.trait(.{ .x = 100.0, .y = 100.0 });
const DamagedHealthFactory = HealthFactory.trait(.{ .current = 50 });

pub const PlayerTests = struct {
    var registry: *ecs.Registry = undefined;

    test "tests:before" {
        Factory.resetSequences();
        registry = ECS.createRegistry(ecs.Registry);
    }

    test "tests:after" {
        ECS.destroyRegistry(registry);
    }

    test "player spawns at origin" {
        const player = ECS.createEntity(registry, .{
            .position = PlayerPositionFactory.build(.{}),
            .velocity = VelocityFactory.build(.{}),
            .health = HealthFactory.build(.{}),
        });

        // Verify player setup
        try expect.toBeTrue(registry.has(Position, player));
        try expect.toBeTrue(registry.has(Health, player));
    }

    test "damaged player has reduced health" {
        const player = ECS.createEntity(registry, .{
            .position = PlayerPositionFactory.build(.{}),
            .health = DamagedHealthFactory.build(.{}),
        });

        const health = registry.get(Health, player);
        try expect.equal(health.?.current, 50);
        try expect.equal(health.?.max, 100);
    }
};

pub const EnemyTests = struct {
    var registry: *ecs.Registry = undefined;

    test "tests:before" {
        Factory.resetSequences();
        registry = ECS.createRegistry(ecs.Registry);
    }

    test "tests:after" {
        ECS.destroyRegistry(registry);
    }

    test "spawn multiple enemies" {
        const enemies = ECS.createEntities(registry, 5, .{
            .position = EnemyPositionFactory.build(.{}),
            .velocity = VelocityFactory.build(.{ .dx = -1.0 }),
            .health = HealthFactory.build(.{}),
        });
        defer std.testing.allocator.free(enemies);

        try expect.toHaveLength(enemies, 5);

        for (enemies) |enemy| {
            try expect.toBeTrue(registry.has(Position, enemy));
            try expect.toBeTrue(registry.has(Velocity, enemy));
        }
    }
};
```

## Best Practices

1. **Always reset sequences** in `beforeAll` or `before` hooks to ensure test isolation
2. **Use arena allocators** when using `Factory.sequenceFmt()` to avoid memory leak reports
3. **Define factory traits** for common entity archetypes (player, enemy, powerup, etc.)
4. **Use Let for memoization** when the same registry is used across multiple tests
5. **Clean up in after hooks** - always call `destroyRegistry()` and free batch-created entities
6. **Leverage sequences** for unique entity IDs and names

## See Also

- [Factory Guide](Factory-Guide) - Complete guide to ZSpec's Factory system
- [examples/ecs_integration_test.zig](https://github.com/apotema/zspec/blob/main/examples/ecs_integration_test.zig) - Comprehensive integration examples
- [usage/ecs/](https://github.com/apotema/zspec/tree/main/usage/ecs) - Complete example project with game entities
- [zig-ecs Documentation](https://github.com/prime31/zig-ecs)
