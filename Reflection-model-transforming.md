Use of reflection or code generation libraries for transforming of larger data structures of the same field names is justified. If that's not the case stick to [[standard programmatic model transforming]].

# Quick Start Guide
This is a quick start guide to adoption of an example reflection model transforming library named `Foo`.  
For real life implementations (using [dozer](http://dozer.sourceforge.net/), [orika](http://orika-mapper.github.io/orika-docs/) and [selma](http://www.selma-java.org/)), see [unit test examples](https://github.com/InterstellarOcean/terraforming/tree/master/src/test/java/org/interstellarocean/terraforming/model/refl).

#### See also
* [Reflection package-summary](http://terraforming.interstellarocean.org/v/1.0/apidocs/index.html?org/interstellarocean/terraforming/reflection/package-summary.html) javadoc

## Add project dependency

Add library dependency to your project. Below example is for maven's `pom.xml`.

```xml
<dependency>
	<groupId>org.bar</groupId>
	<artifactId>Foo</artifactId>
	<version>1.0</version>
</dependency>
```

## Implement provider

```java
public class FooModelTransformerProvider implements ReflectionModelTransformerProvider {

	private final FooFactory fooFactory;

	@Inject // @Autowired, etc.
	public FooModelTransformerProvider(FooFactory fooFactory) {
		this.fooFactory = fooFactory;
	}

	@Override
	public boolean provides(Class<?> library) {
		return org.bar.Foo.class.equals(library);
	}

	@Override
	public <SOURCE, DESTINATION> ReflectionModelTransformerBuilder<SOURCE, DESTINATION> builder() {
		return sourceType -> destinationType -> excludeFieldNames -> () -> {

			FooConfigurator<SOURCE, DESTINATION> fooConfigurator = fooFactory.classTransformerConfigurator(sourceType, destinationType);
			excludeFieldNames.forEach(fieldName -> fooConfigurator.exclude(fieldName));
			fooConfigurator.register();

			TransformerFacade<SOURCE, DESTINATION> reflectionModelTransformer = fooFactory.getTransformerFacade(sourceType, destinationType);
			return source -> destination -> {
				reflectionModelTransformer.transform(source, destination);
				return destination;
			};

		};

	}

}
```

#### See also
* [ReflectionModelTransformerProvider](http://terraforming.interstellarocean.org/v/1.0/apidocs/index.html?org/interstellarocean/terraforming/reflection/ReflectionModelTransformerProvider.html) javadoc

## Implement reflection model transformer

```java
public class FooToDtoModelTransformer implements ToDtoModelTransformer<FooDomain, FooDto> {

	// This is the only contact with actual reflection transforming library. Easy to change if needed!
	private static final Class<?> FOO_LIBRARY = org.bar.Foo.class;

	private final ReflectionModelTransformerFactory reflectionModelTransformerFactory;

	private ReflectionModelTransformer<FooDomain, FooDto> toDtoReflectionModelTransformer;

	@Inject // @Autowired, etc.
	public FooToDtoModelTransformer(ReflectionModelTransformerFactory reflectionModelTransformerFactory) {
		this.reflectionModelTransformerFactory = reflectionModelTransformerFactory;
	}

	@PostConstruct
	void buildReflectionModelTransformer() {
		ReflectionModelTransformerBuilder<FooDomain, FooDto> builder = reflectionModelTransformerFactory.getBuilderFor(FOO_LIBRARY);
		toDtoReflectionModelTransformer = builder
				.from(FooDomain.class)
				.to(FooDto.class)
				.excludeFields(emptyList())
				.build();
	}

	@Override
	public FooDto toDto(FooDomain domain) {
		return toDtoReflectionModelTransformer.from(domain).to(new FooDto());
	}

}
```

#### See also
* [ReflectionModelTransformer](http://terraforming.interstellarocean.org/v/1.0/apidocs/index.html?org/interstellarocean/terraforming/reflection/ReflectionModelTransformer.html) javadoc
