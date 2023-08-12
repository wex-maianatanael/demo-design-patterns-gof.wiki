## Builder Pattern

This patter let us to construct complex objects step by step. Through this pattern, we're able to create objects composed of different parts, allowing flexible and controlled construction.

- Class diagram

<img width="537" alt="image" src="https://github.com/wex-maianatanael/demo-design-patterns-gof/assets/97063562/06e41792-e9ce-4400-a25b-9e3e916e0f74">

## Benefits

1. **Separation of concerns:** The Builder pattern allows for the separation of constructing a complex object from its representation. This makes the code more modular and easier to understand, as each construction part is handled by a specific component.

2. **Flexible construction:** With the Builder pattern, you can create different variants of the same complex object using different builders. This is useful when you have various configurations or construction options for an object.

3. **Encapsulation:** The Builder pattern encapsulates the construction process in a specific object, hiding the details of how the object is assembled. This reduces the complexity of the code that creates the object and prevents the client from dealing with internal details.

4. **Avoids telescopic constructors:** Telescopic constructors occur when you have a series of overloaded constructors with different sets of parameters. This can lead to confusing and hard-to-maintain code. The Builder pattern addresses this issue by allowing you to define relevant parameters separately and pass them to the builder as needed.

5. **Improves readability:** Using a Builder pattern can make the code more readable, especially when dealing with complex objects that have many attributes or possible configurations. This is because the construction process is divided into clear steps.

6. **Facilitates adding new components:** If you need to add new parts to a complex object, the Builder pattern makes it easier as you can extend the Builder class to handle the new parts and adjust the construction process as needed.

7. **Reduction of errors:** When using a Builder pattern, there are fewer chances of making mistakes due to incorrect attribute configuration or actions being out of order, as the construction process is structured and controlled.

8. **Standardization:** The Builder pattern defines a clear interface for constructing complex objects. This helps establish a development standard that the team can follow, leading to more consistent and higher-quality code.

## Downsides

1. **Additional Complexity:** Implementing the Builder pattern can increase code complexity, especially when dealing with objects that don't have many attributes or configurations. This is because you need to create additional classes (the Builders) and manage interactions between these classes.

2. **Repetitive Code:** In some cases, you might end up repeating code in different Builders, especially if there are similar parts in various variants of the built object. This can lead to redundant maintenance and potential errors.

3. **Memory Consumption:** In certain scenarios, using Builders can result in additional memory allocation, especially if each Builder maintains a complete copy of the object being constructed. This can impact performance and resource consumption.

4. **Configuration Complexity:** While the Builder pattern helps configure complex objects in a controlled manner, there can be cases where configuring different parts of the object becomes complex and confusing, especially with many configuration options.

5. **Performance Overhead:** The step-by-step construction process introduces some performance overhead, as it involves multiple method calls and interactions between Builders and the objects being built. In some cases, this could be an issue in systems with strict performance requirements.

6. **Learning Curve:** If team members are not familiar with the Builder pattern, there might be a learning curve involved in understanding and correctly implementing the pattern. This can increase the time required to develop and maintain the code.

7. **Increased Codebase:** Implementing the Builder pattern will result in an increased project codebase. This might not be an issue for large and complex projects, but it could be overkill for smaller or less complex projects.

8. **Not Always Necessary:** The Builder pattern is most valuable when you need to create complex objects with many parts and configurations. In some simple cases, adopting the Builder pattern might be overkill and introduce unnecessary complexity.

9. **Additional Maintenance:** Each Builder needs to be maintained and updated as the underlying object evolves. This can increase the maintenance burden, especially when significant changes occur to the built object.

## Where to apply

🚧 