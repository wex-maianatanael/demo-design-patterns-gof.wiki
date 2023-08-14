## Overview

This patter let us to construct complex objects step by step. Through this pattern, we're able to create objects composed of different parts, allowing flexible and controlled construction.

- Class diagrams:
  - ℹ️ _You can open this image in another tab to get a better resolution._

  - Interfaces:

    <img width="565" alt="image" src="https://github.com/wex-maianatanael/demo-design-patterns-gof/assets/97063562/0c983521-a67b-43c9-984a-583ce8fd27d3">

  - Builders:

    <img width="537" alt="image" src="https://github.com/wex-maianatanael/demo-design-patterns-gof/assets/97063562/5a8bfb4d-47bc-48c5-8d12-38743d5d4ab8">

  - Director:

    <img width="138" alt="image" src="https://github.com/wex-maianatanael/demo-design-patterns-gof/assets/97063562/a892fd66-ec0a-4efd-8983-1f40a2cd3fb9">

  - DTOs:

    <img width="547" alt="image" src="https://github.com/wex-maianatanael/demo-design-patterns-gof/assets/97063562/1b3797ca-65db-4331-b945-983a6141f8f4">

  - Domain entities:

    <img width="563" alt="image" src="https://github.com/wex-maianatanael/demo-design-patterns-gof/assets/97063562/b1dd6d80-c010-4857-9a84-a18bff67211a">

## Benefits

1. **Separation of concerns:** 
> _The Builder pattern allows for the separation of constructing a complex object from its representation. This makes the code more modular and easier to understand, as each construction part is handled by a specific component._

2. **Flexible construction:** 
> _With the Builder pattern, you can create different variants of the same complex object using different builders. This is useful when you have various configurations or construction options for an object._

3. **Encapsulation:** 
> _The Builder pattern encapsulates the construction process in a specific object, hiding the details of how the object is assembled. This reduces the complexity of the code that creates the object and prevents the client from dealing with internal details._

4. **Avoids telescopic constructors:** 
> _Telescopic constructors occur when you have a series of overloaded constructors with different sets of parameters. This can lead to confusing and hard-to-maintain code. The Builder pattern addresses this issue by allowing you to define relevant parameters separately and pass them to the builder as needed._

5. **Improves readability:** 
> _Using a Builder pattern can make the code more readable, especially when dealing with complex objects that have many attributes or possible configurations. This is because the construction process is divided into clear steps._

6. **Facilitates adding new components:** 
> _If you need to add new parts to a complex object, the Builder pattern makes it easier as you can extend the Builder class to handle the new parts and adjust the construction process as needed._

7. **Reduction of errors:** 
> _When using a Builder pattern, there are fewer chances of making mistakes due to incorrect attribute configuration or actions being out of order, as the construction process is structured and controlled._

8. **Standardization:** 
> _The Builder pattern defines a clear interface for constructing complex objects. This helps establish a development standard that the team can follow, leading to more consistent and higher-quality code._

## Downsides

1. **Additional Complexity:** 
> _Implementing the Builder pattern can increase code complexity, especially when dealing with objects that don't have many attributes or configurations. This is because you need to create additional classes (the Builders) and manage interactions between these classes._

2. **Repetitive Code:** 
> _In some cases, you might end up repeating code in different Builders, especially if there are similar parts in various variants of the built object. This can lead to redundant maintenance and potential errors._

3. **Memory Consumption:** 
> _In certain scenarios, using Builders can result in additional memory allocation, especially if each Builder maintains a complete copy of the object being constructed. This can impact performance and resource consumption._

4. **Configuration Complexity:** 
> _While the Builder pattern helps configure complex objects in a controlled manner, there can be cases where configuring different parts of the object becomes complex and confusing, especially with many configuration options._

5. **Performance Overhead:** 
> _The step-by-step construction process introduces some performance overhead, as it involves multiple method calls and interactions between Builders and the objects being built. In some cases, this could be an issue in systems with strict performance requirements._

6. **Learning Curve:** 
> _If team members are not familiar with the Builder pattern, there might be a learning curve involved in understanding and correctly implementing the pattern. This can increase the time required to develop and maintain the code._

7. **Increased Codebase:** 
> _Implementing the Builder pattern will result in an increased project codebase. This might not be an issue for large and complex projects, but it could be overkill for smaller or less complex projects._

8. **Not Always Necessary:** 
> _The Builder pattern is most valuable when you need to create complex objects with many parts and configurations. In some simple cases, adopting the Builder pattern might be overkill and introduce unnecessary complexity._

9. **Additional Maintenance:** 
> _Each Builder needs to be maintained and updated as the underlying object evolves. This can increase the maintenance burden, especially when significant changes occur to the built object._

## Where to apply

The Builder design pattern is especially useful when you need to create complex objects that have many parts and possible configurations. Here are some situations where you might consider applying the Builder pattern:

**Construction of Complex Objects:** 
> _The Builder pattern is ideal for objects that have many attributes and parts, and where direct creation of an object using a single constructor would become confusing or inefficient._

**Different Configurations:** 
> _When you need to create multiple variants of an object with different configurations or options, the Builder pattern allows you to define different builders to handle these variations._

**Step-by-Step Construction Process:**
> _If constructing an object involves several steps that must be performed in a specific order, the Builder pattern helps organize the construction process into clear steps._

**Hiding Complexity:**
> _If the object construction process is complex and involves multiple interactions between parts, the Builder pattern helps hide this complexity from clients creating the objects._

**Avoiding Telescopic Constructors:**
> _When you have a large number of constructor parameters or many possible parameter combinations, the Builder pattern avoids creating overloaded and hard-to-understand constructors._

**Code Reusability:**
> _The Builder pattern allows you to reuse common construction code between different complex objects, making maintenance easier and reducing code duplication._

**Conditional Creation Scenarios:**
> _If creating a complex object involves conditional scenarios or complex logic to determine which parts should be included, the Builder pattern can help manage these situations in an organized manner._

**Abstraction of Construction:**
> _The Builder pattern separates the object construction logic into specialized builders. This allows you to create a clean abstraction of construction, making the code more modular and readable._

Common examples of applying the Builder pattern include creating documents in a word processor, assembling customized product orders in an e-commerce system, or building complex queries in a database system.

## External Refs.

1. [Refactoring Guru - Builder Pattern](https://refactoring.guru/design-patterns/builder)