Standard, programmatic model transforming, that doesn't use reflection or code generation, is actually preferred way to implement model transformers. However use of reflection or code generation for transforming of larger data structures of the same field names is justified.

Create separate components for model transformers, according to [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle).

Model transformer should implement one of the interfaces:

* `ModelTransformer<DOMAIN, DTO>` for bi-directional transforming
* `ToDtoModelTransformer<DOMAIN, DTO>` or  
`ToDomainModelTransformer<DTO, DOMAIN>` for unidirectional transforming

All above interfaces adds collection transforming to the implementation.

See also source code of [unit tests](../tree/master/src/test/java/org/interstellarocean/terraforming/model/standard) for examples.