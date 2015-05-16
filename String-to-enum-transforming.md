Typical `String` to `Enum` transforming uses `Enum.valueOf(String)` method, or its excellent replacement [`Enums.getIfPresent(Class,String)`](http://docs.guava-libraries.googlecode.com/git/javadoc/com/google/common/base/Enums.html#getIfPresent(java.lang.Class,%20java.lang.String)) from [Guava](http://code.google.com/p/guava-libraries/wiki/GuavaExplained) library.
But often above are not sufficient, and use of string-to-enum map is required. However implementing transformation using map may be done in a unsafe way (e.g. missing mappings, duplicates, etc.). To be sure that string-enum mappings are correct and complete, a construct described below may be used. 

The example below use enum mapping to provide alternate enum names.  
`Status.lenientValueOf(String)` should be used as an replacement of `Enum.valueOf(String)`.

```java
import static java.util.Optional.ofNullable;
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

Please note the following:

1. The enum constant declarations. Strings are the alternate names of enums meant to be accepted when transforming from string.
1. To make mapping safe, it is required to provide non-empty alternate names list for every enum constant. No empty list nor `null` values are accepted.  
However that verification may be explicitly waived if needed [#2](../issues/2). See also below.
1. `NONE` constant value seems to be left without an alternate name(s). That would mean it's not possible to transform to that value. But thanks to use of optional `includeSelf` method, a constant provides itself's name as a mapped name.
1. `EMPTY` constant is mapped from an empty string. Depending on the need that may be correct, but otherwise should be avoided as unclean in favor of an empty mapping [#2](../issues/2).

See a [unit test](../tree/master/src/test/java/org/interstellarocean/terraforming/lenient/LenientTest.java) that illustrates use of above implementation.

Ensure you write a test that initializes the enum to make all above verification to work for you before you run into production.

See also source code of [unit tests](../tree/master/src/test/java/org/interstellarocean/terraforming/lenient) as examples, including [safety tests](../tree/master/src/test/java/org/interstellarocean/terraforming/lenient/safety).