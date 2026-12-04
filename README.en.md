<div align="center">

# JsonBuilder

[Português](README.md) | English

A **hand-written Java object to JSON serializer**, using Reflection, recursion and a `@Json` annotation that defines which getters go into the output.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

</div>

## About

A study project built as a college exercise. The idea was to generate JSON from any class without libraries like Jackson or Gson, to understand how they work inside.

## How it works

1. The `@Json` annotation (`@Retention(RUNTIME)`, `@Target(METHOD)`) marks the getters to serialize.
2. `jsonBuilder(object, tabs)` walks the class's declared methods and invokes those that are public, take no parameters and have `@Json`. The key name comes from the getter (`getCity` becomes `city`).
3. Each value is handled by type:

| Value | Output |
|---|---|
| Number, boolean or `null` | no quotes |
| Text and other types | quoted |
| List | JSON array, including nested lists |
| Object from a class in the project | new JSON object generated recursively, with growing indentation |

4. The result is shown in a Swing window with a `JTextArea`.

The example serializes a `User` with an `Address`, which holds a `City` and a list of numbers.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Java Reflection | `getDeclaredMethods`, `Method.invoke`, modifier checks |
| Custom annotations | `@Json` on methods, read at runtime |
| Recursion | Nested objects and lists with indentation |
| Swing | Simple window to display the generated JSON |
| Maven (assembly plugin) | Building an executable JAR |

## Getting started

Open the project in an IDE with Maven support and run `org.example.Main`, or build the JAR with `mvn package`.

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
