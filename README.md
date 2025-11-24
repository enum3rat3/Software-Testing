# Algorithmic Testing Framework — README

## Overview
This repository provides a comprehensive testing framework for algorithmic solutions. It combines unit testing, property-based testing, mutation testing,performance evaluation, and automated pipelines to ensure correctness, robustness, and maintainability of algorithm implementations.

## Goals
- Ensure correctness across typical and edge-case inputs
- Measure and improve test effectiveness via mutation testing
- Detect performance regressions and non-deterministic failures

## Table of Contents
- Development environment
- Project layout
- Testing methodologies
- Test data and harness
- Reporting and metrics
- Best practices

## Development environment (configuration)
Prerequisites
- JDK 18+
- Build tools: Maven

Recommended IDE / plugins
- Visual Studio Code
- IntelliJ IDEA (for JVM projects): Gradle/Maven integration, PIT plugin

## Testing methodologies
1. Unit Testing
   - Fast, isolated tests covering typical and edge cases
2. Mutation Testing
   - Use PIT (Pitest) for JVM projects to evaluate test effectiveness
   - Workflow: generate mutants → run test suite → analyze survivors → strengthen tests