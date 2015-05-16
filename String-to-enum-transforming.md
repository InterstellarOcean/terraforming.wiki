`String` to `Enum` transforming is already supported by the `Enum.valueOf(String)` method, and its excellent replacement [`Enums.getIfPresent(Class,String)`](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/base/Enums.html#getIfPresent(java.lang.Class,%20java.lang.String)) from [Guava](http://code.google.com/p/guava-libraries/wiki/GuavaExplained) library.
However implementing such transformation may be done in a unsafe way. To be sure that string-enum mappings are correct and complete, a construct described below may be used. 

The example below use enum mapping to provide alternate enum names.  
`Status.lenientValueOf(String)` should be used as an replacement of `Enum.valueOf(String)`.

```java
import static org.interstellarocean.terraforming.util.EnumInitUtil.safeMap;

public enum Status {

	NEW		("BEGIN", "START"),
	RUNNING	("IN PROGRESS",	"IN-PROGRESS", "IN_PROGRESS", "STARTED"),
	ADVANCED("ALMOST"),
	FINISHED("END",	"DONE"),
	NONE	(), // allowed only because includeSelf() is used
	EMPTY	(""), // allowed, but note below implementation ignores empty strings: a way to skip mapping although it is required
	;

	// Workaround for "illegal reference to static field from initializer" compilation error in constructor
	private static class Lenient {
		private static final Map<String, Status> names = new HashMap<>();
	}

	private Status(String... lenientNames) {
		safeMap(this).from(lenientNames).includeSelf(Status::name).withStore(Lenient.names);
	}

	public static Optional<Status> lenientValueOf(String lenientName) {
		return ofNullable(Lenient.names.get(normalize(lenientName)));
	}

	private static String normalize(String lenientName) {
		// may use Guava's Strings.nullToEmpty(String).trim().toUpperCase() to eliminate this 'if'
		if (lenientName == null) {
			return null;
		}
		lenientName = lenientName.trim().toUpperCase();
		if (lenientName.isEmpty()) {
			return null;
		}
		return lenientName;
	}

}
```

Note enum constant declarations, strings are the alternate names of enums meant to be accepted when transforming from string. 

Ensure you write a test that initializes the enum to make all above verification to work for you before you run into production.

See also source code of [unit tests](../tree/master/src/test/java/org/interstellarocean/terraforming/lenient) as examples, including [safety tests](../tree/master/src/test/java/org/interstellarocean/terraforming/lenient/safety).