Dear @plp-heig-vd/students,

The second project of the semester begins today. Here are the instructions.

### Project

Design and implement an original programming language. Choose whether to build an interpreter or a compiler, and use the implementation language of your choice.

The language must provide at least:

- **Original syntax:** Your own syntax, not an existing language’s syntax with renamed keywords
- **Expressions:** Ways to combine values and compute results
- **Functions:** Function definitions and calls
- **Control flow:** Conditional execution and repetition

You are free to support more advanced programming constructs, which may earn bonus credit.

### Team

Form a team of two, create a GitHub repository, and invite me as a collaborator.

### Proposal

Write a specification of the language you plan to build in the repository README. Include:

- **Description:** A one-line description of the language’s purpose
- **Paradigm:** The programming paradigm or paradigms the language will support
- **Syntax:** The language’s context-free grammar in BNF or EBNF
- **Typing:** Whether the language is statically or dynamically typed
- **Execution model:** Whether the language is interpreted or compiled
- **Example:** A short program and its expected result

Make sure the project’s scope is substantial yet achievable within the time available.

Submit the proposal as a pull request and request my review by **December 4, 2026, at 11:55 p.m.**

### Implementation

Implement the language described in your proposal.

If you choose a **compiler**, implement:

1. **Lexical analysis:** Convert source text into tokens.
2. **Syntax analysis:** Parse tokens into a structured representation of the program.
3. **Semantic analysis:** Check the language’s semantic rules, including name resolution and any checks required by its type system.
4. **Code generation:** Translate the program into instructions for a virtual machine.
5. **Virtual machine:** Implement a virtual machine to execute the generated instructions.

If you choose an **interpreter**, implement:

1. **Lexical analysis:** Convert source text into tokens.
2. **Syntax analysis:** Parse tokens into a structured representation of the program.
3. **Semantic analysis:** Check the language’s semantic rules, including name resolution and any checks required by its type system.
4. **Interpreter:** Execute the parsed program according to the language’s semantics.
5. **REPL:** Provide a read–eval–print loop for interactive execution.

You may use only the standard library of your implementation language and third-party testing libraries. Implement the language-processing stages yourself; third-party lexers, parser generators, and compiler frameworks are not allowed.

AI is allowed, but use only concepts taught in class and understand every line you submit. I may ask you to explain part of your code; failure to do so may reduce your grade.

Complete the implementation by **January 29, 2027, at 11:55 p.m.**

### Grading

The project will be graded on the following criteria:

1. **Functionality:** Working features and execution behavior that match the specification.
2. **Modularity:** Clearly separated stages, with focused functions and modules that separate concerns.
3. **Reliability:** Robust handling of invalid input and runtime errors, with clear error messages.
4. **Code quality:** Readable, maintainable code without needless complexity.
5. **Testing:** Meaningful tests of valid programs, invalid programs, and edge cases.

### Questions

If you have questions about these instructions, ask them in this discussion thread. For questions specific to your project, ask them in your team’s GitHub repository and mention me.
