# Motivation
Model transforming (also: mapping, converting) is a technique supporting modules/tiers separation. In most applications the same patterns are followed: module's domain model that supports its business logic is transformed to [Data Transfer Object (DTO)](http://en.wikipedia.org/wiki/Data_transfer_object) each time data need to be passed out of the business tier or to the other module in business tier. Reverse process is also applicable. That technique supports information hiding and allow to keep modules and tiers coupling minimal and well defined by [API](http://en.wikipedia.org/wiki/Application_programming_interface).

It's useful to augment model transforming with a common interface to make use of polymorphic transformation and to enhance reuse (e.g. for collections transformations).

## Automated model transforming

It's also useful to support model transforming with automation where possible and justified. However automated model transforming has its limitations, of witch greatest is an increased complexity: e.g. each existing automated model transforming library supports different features that requires specific configurations.  
For above reason implementors are strongly discouraged [1] from using automated model transforming's features that requires any specific configuration.

### See also:

1. [Java Bean Mapping is wrong, let's fix it! @javatronic.fr](http://www.javatronic.fr/articles/2014/05/21/java_bean_mapping_is_wrong_lets_fix_it.html)  
Recommended way to use automated model transforming
1. [Dozer vs Orika vs Manual @sokolenko.me](http://blog.sokolenko.me/2013/05/dozer-vs-orika-vs-manual.html)  
Comparison of automated and programmatic model transforming
1. [Java Object to Object Mapper @javacodegeeks](http://www.javacodegeeks.com/2013/10/java-object-to-object-mapper.html)  
List of automated model transforming libraries
