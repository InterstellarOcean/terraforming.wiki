Tightly-coupled enum transforming is easy, there is a little to add to make that safe for runtime. For one-to-one mapping it's enough to ensure you won't pass null to the constructor (see the example below). Remember to add an unit test that initializes your enum and you are safe for runtime.

```java
import static org.interstellarocean.terraforming.util.EnumInitUtil.nullMappingError;

public enum Status {

	NEW		(STATIC),
	RUNNING	(DYNAMIC),
	ADVANCED(DYNAMIC),
	FINISHED(STATIC),
	;

	public enum Reduced {
		STATIC,
		DYNAMIC;
	}

	private final Reduced reduced;

	private Status(Reduced reduced) {
		this.reduced = ofNullable(reduced)
				.orElseThrow(nullMappingError(this));
	}

	public Reduced asReduced() {
		return reduced;
	}

}
```

Note the constructor implementation. It will throw `AssertionError` for null argument. Throwing an error is safer in case any bug would sneak out to the runtime, it will then fail fast more surely than when throwing exceptions that may be caught.

See also source code of [unit tests](../../tree/master/src/test/java/org/interstellarocean/terraforming/reduced) as examples, including [safety tests](../../tree/master/src/test/java/org/interstellarocean/terraforming/reduced/safety).

Continue to [[Loosely-coupled enum transforming]]