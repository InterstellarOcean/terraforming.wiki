# Verification of map's `values()`

Verification performed by `EnumInitUtil` includes completeness check, and that includes both `keySet` and `values` collections of the managed map, if only possible.

When transforming from an other enum, the `keySet` verification requires calling of `EnumInitUtil.assertAllMapped(EnumMap)` to ensure all the other's (source, transformed from) enum values has been included. When transforming from other types (e.g. `String`), the source completeness is undefined and can't be verified.

However one may notice that the map's `values()` collection is never verified explicitly. But that is considered unnecessary as done another way -- for the following reasons:

1. Values of the managed map are the target enum constant values -- the enum that is the result of transformation.
1. Above is true for both transforming from an other enum and from other types, e.g. strings.
1. Mappings are always defined in target's enum declaration.
1. To ensure map's values are complete, it is sufficient to ensure each enum constant's mapping consist of a non-empty (and non-null) mappings collection (i.e. the argument to the `EnumInitUtil.SafeMapFrom.from()` method is required to be non-empty).
1. If missing enum constant's mapping is correct, the verification may be waived, see [#2](../issues/2). The `values()` collection will be then incomplete, but the other enum's constants will still be verified for maximum safety.

If you see any issues, please discuss in issue [#10](../issues/10).

See also issues: [#10](../issues/10), [#2](../issues/2).