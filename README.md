# QCalc - OOP Calculator

A Java calculator application demonstrating Object-Oriented Programming concepts including inheritance, polymorphism, and method overloading through a calculator class hierarchy.

## Overview

QCalc implements three types of calculators in an inheritance hierarchy:

- **StandardCalculator** — Basic arithmetic operations (add, subtract, multiply, divide) with overflow detection
- **ScientificCalculator** — Extends Standard with trigonometric functions (sin, cos, tan), logarithm, and roots
- **LogicCalculator** — Extends Standard with bitwise operations (AND, OR, XOR, NOT)

## Tech Stack

- Java
- Gradle 7.4.2
- JUnit 5

## Project Structure

```
app/src/main/java/com/crio/qcalc/
├── app/
│   └── App.java              # Entry point
├── StandardCalculator.java   # Base calculator with arithmetic ops
├── ScientificCalculator.java # Trig, log, sqrt, cbrt, square
└── LogicCalculator.java      # Bitwise AND, OR, XOR, NOT
```

## Key Concepts Demonstrated

- **Inheritance** — ScientificCalculator and LogicCalculator extend StandardCalculator
- **Polymorphism** — `printResult()` is overridden in each subclass
- **Method Overloading** — Arithmetic operations support both `int` and `double` parameters
- **Overflow Handling** — Double overflow detection with ArithmeticException
- **Static Methods** — `getVersion()` in each calculator class

## Build & Run

```bash
# Build the project
./gradlew build

# Run the application
./gradlew run

# Run tests
./gradlew test
```

## Author

Balaji R — Crio.Do
