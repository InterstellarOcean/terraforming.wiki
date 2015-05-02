[[Simple tightly-coupled enum transforming]] is often unsuitable for well-designed tiered system where tier dependencies are unidirectional and strictly controlled. That is also true for other libraries enums that can't be modified. Transforming independent enums can be unsafe, especially when reducing number of enum instances, and when only the reduced enum may reference the source enum. That is the case when REST model uses reduced number of instances comparing to the domain model enum.

Domain model enum. Note domain tier can't reference REST tier. Otherwise it would be easy! :O)

```java
public enum Status {

	NEW,
	RUNNING,
	ADVANCED,
	FINISHED;

}
```

REST model enum. REST can reference domain, and uses map for translation from domain.

```java
import static org.interstellarocean.terraforming.util.EnumInitUtil.assertAllMapped;
import static org.interstellarocean.terraforming.util.EnumInitUtil.safeMap;

public enum Reduced {

	STATIC	(of(NEW, FINISHED)),
	DYNAMIC	(range(RUNNING, ADVANCED)),
	;

	// Workaround for "illegal reference to static field from initializer" compilation error in constructor
	private static class ReducedMap {
		private static final EnumMap<Status, Reduced> values = new EnumMap<>(Status.class);
	}

	static {
		// Required to guarantee safety
		assertAllMapped(ReducedMap.values);
	}

	private Reduced(EnumSet<Status> statuses) {
		safeMap(this).from(statuses).withStore(ReducedMap.values);
	}

	public static Reduced valueOf(Status status) {
		return ReducedMap.values.get(status);
	}

}
```

Above example uses typical enum translation using map.

There are some significant enhancements, however:

1. Map container is wrapped with additional static class. That enables referencing the map from constructor, and allows keeping the code straightforward and clean. Note this is done without compromising information hiding principle.
1. Static initializer calls `assertAllMapped` method that verifies mapping completeness. The method will throw when domain enum has been extended with new instance for which mapping in missed in REST enum, for example.
1. In constructor the enum instance mapping is added to the map. Additionally all required safety checks are performed to keep code robust.

After that transforming `Status` to `Reduced` using `valueOf()` method is just fun and guarantees *) to never return `null` at runtime.

*) Ensure you write a test that initializes the enum to make all above verifications to work for you before you run into production.
