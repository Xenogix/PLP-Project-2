# PLP - Project 2 - Cadence

## Description

Cadence is a small programming language for writing musical loops, combining them, and exporting the result to a file.

## Paradigm

Cadence is a **functional** language:

- A program is a list of statements, and most of them are definitions. A definition binds a name to a value with `:=`. There is no assignment, and a value never changes.
- A name is defined only once, and before it is used. A function can still call itself.
- Every construct that computes something is an expression, including `if ... then ... else ...`.
- Functions are defined by an expression and may be recursive.
- Repetition is written with recursion and with list comprehensions (`[for x in xs yield ...]`), not with loop statements.
- Music is built by combining values with operators (`+`, `&`, `*`, `@`, `:`), each of which returns a new value.

The only statements with an effect are `print`, `play` and `export`.

## Key concepts

Cadence has three musical types, each built from the previous one:

| Type | Made of | Meaning | Examples |
|------|---------|---------|----------|
| `Note` | a pitch and a waveform | **What is played**, and by which instrument | `C4`, `G#5`, `C2@square` |
| `Step` | a `[Note]` and a duration | What is struck **at one instant**, and for how long | `C4:1`, `[C4, E4, G4]:4`, `_:1/2` |
| `Loop` | a list of voices, each voice being a `[Step]` | A piece of music | `loop([C4:1, E4:1])` |

- **Note**. A note has no duration. Adding an integer to a note transposes it by that many semitones and keeps its waveform. `C4 + 7` is `G4`. A note literal uses the `sine` waveform. `C2@square` is the same pitch played by a square wave.

- **Step**. The `:` operator gives a duration, in beats, to a note or to a list of notes. A step with one note is a single note. `C4:1` is a C4 held for one beat. A step with several notes is a chord, and all its notes last the same time. `[C4, E4, G4]:4` is a C major chord held for four beats. A step with no notes is a rest. `_` is the empty list of notes, so `_:1` is a rest of one beat. A rest is therefore not a note.
 
- **Loop**. A loop is a piece of music with a duration. It is stored as a list of voices. Inside a voice, the order of the steps is the order in which they are played. Each step starts when the previous one ends. The voices of a loop all start together and all have the same total duration, which is the duration of the loop. Two voices may divide that duration differently, which is how polyrhythms and held notes under a melody are written.

  A voice is not a type of the language. A program never names or handles a voice, only loops. Voices only appear as the result of the three ways to build a loop. `loop` makes a loop with one voice, `&` stacks voices, and `+` extends them.

### Note algebra

Notes behave like points on a line, and integers like distances in semitones between them:

| Expression | Type | Meaning | Example |
|------------|------|---------|---------|
| `note + n`, `note - n` | `Note` | The note transposed up or down by `n` semitones. The waveform is kept. | `C4 + 7` is `G4` |
| `a - b` | `Int` | The interval from `b` to `a`, in semitones. The waveforms are ignored. | `G4 - C4` is `7` |
| `a == b`, `a != b`, `a < b`, `a <= b`, `a > b`, `a >= b` | `Bool` | Compares the pitches. The waveforms are ignored. | `C4 == C4@square` is `true` |

Every operator of this table looks only at the pitch. The waveform of a note is read with `wave`. For example, `wave(C4@square)` is `square`. Two waveforms can be compared with `==` and `!=`.

Adding two notes has no musical meaning, so `a + b` is a type error. The supported range goes from `C0` to `B9`, and a transposition that leaves it is a runtime error.

Two spellings of the same pitch are the same note. `E#4` is `F4` and `B#4` is `C5`, so `E#4 == F4` is `true`, and both are printed as `F4`.

### Waveforms

A fourth type, `Waveform`, has four values: `sine`, `square`, `saw` and `triangle`. The `@` operator assigns a waveform to anything that contains notes. `x @ w` returns a copy of `x` in which every note uses the waveform `w`, and `x` can be:

| Left operand | Example |
|--------------|---------|
| a `Note` | `C2@square` |
| a `[Note]` | `[C4, E4, G4]@saw` |
| a `Step` | `(C4:1)@triangle` |
| a `Loop` | `loop([C4:1, E4:1])@square` |

`@` and `:` work the same way. Each attaches a property to the value on its left, a waveform for `@` and a duration for `:`.

A waveform is an ordinary value, so it can be bound to a name or passed to a function.

### Loop algebra

- `a & b` plays `a` and `b` **together**. Both start at the same time. Its duration is the longer of the two, and the shorter loop is followed by a rest.
- `a + b` plays `a` **then** `b`. `b` starts when `a` ends. Its duration is the sum of the two.
- `a * n` repeats `a` `n` times. It is the same as `a + a + ... + a`.

Every operator keeps the rule that all the voices of a loop have the same duration. Where a voice would be shorter, it is completed with a rest.

### Built-in functions

These functions are implemented in the interpreter, not written in Cadence. They are the only way to build a loop from steps, and to read back the waveform of a note or the duration of a step.

- `loop(steps: [Step]) -> Loop` builds a loop with a single voice that plays the steps one after the other.
- `wave(note: Note) -> Waveform` returns the waveform of a note. `wave(C2@square)` is `square`.
- `duration(step: Step) -> Fraction` returns the duration of a step, in beats. `duration(C4:1/2)` is `1/2`.

Depending on how the development goes, more functions may be added to the standard library.

## Syntax

```ebnf
<main>          ::= { <statement> }
<statement>     ::= <definition>
                    | 'print' <expr>
                    | 'play' <expr> 'at' <expr>
                    | 'export' <expr> 'at' <expr> 'to' <filepath>
<expr>          ::= 'if' <expr> 'then' <expr> 'else' <expr> | <or>

<definition>    ::= <identifier> [ '(' [ <param> { ',' <param> } ] ')' '->' <type> ] ':=' <expr>
<param>         ::= <identifier> ':' <type>

<or>            ::= <and> { 'or' <and> }
<and>           ::= <not> { 'and' <not> }
<not>           ::= 'not' <not> | <comparison>
<comparison>    ::= <stack> [ ( '==' | '!=' | '<' | '<=' | '>' | '>=' ) <stack> ]
<stack>         ::= <timed> { '&' <timed> }
<timed>         ::= <sum> { ':' <sum> }
<sum>           ::= <term> { ( '+' | '-' ) <term> }
<term>          ::= <voiced> { ( '*' | '/' ) <voiced> }
<voiced>        ::= <unary> { '@' <unary> }
<unary>         ::= '-' <unary> | <primary>
<primary>       ::= <int> | <bool> | <note> | <waveform> | '_'
                    | <identifier>
                    | <call>
                    | <list>
                    | <comprehension>
                    | '(' <expr> ')'

<identifier>    ::= <lowercase> { <uppercase> | <lowercase> | <digit> | '_' }
<call>          ::= <identifier> '(' [ <expr> { ',' <expr> } ] ')'

<int>           ::= <digit> { <digit> }
<bool>          ::= 'true' | 'false'
<note>          ::= <pitch> [ '#' ] <digit>
<waveform>      ::= 'sine' | 'square' | 'saw' | 'triangle'
<list>          ::= '[' [ <expr> { ',' <expr> } ] ']'
<comprehension> ::= '[' 'for' <identifier> 'in' <expr> 'yield' <expr> ']'

<digit>         ::= '0' | '1' | ... | '9'
<lowercase>     ::= 'a' | 'b' | ... | 'z'
<uppercase>     ::= 'A' | 'B' | ... | 'Z'
<pitch>         ::= 'A' | 'B' | ... | 'G'
<filepath>      ::= '"' <pathchar> { <pathchar> } '"'
<pathchar>      ::= any character except '"' and a line break
<type>          ::= 'Int' | 'Fraction' | 'Bool' | 'Note' | 'Step' | 'Loop' | 'Waveform' | '[' <type> ']'
```

A comment starts with `//` and runs to the end of the line. Spaces and line breaks between tokens are ignored.

### Reserved words

The following words are keywords and cannot be used as identifiers:

```text
if    then    else    for     in      yield
and   or      not     true    false
print play    export  at      to
sine  square  saw     triangle
```

`loop`, `wave` and `duration` are not keywords. They are the names of the built-in functions, and a program cannot define them again.

### Operator precedence

From the lowest to the highest:

| Level | Operators | Associativity |
|-------|-----------|---------------|
| 1 | `if ... then ... else ...` | right |
| 2 | `or` | left |
| 3 | `and` | left |
| 4 | `not` | right |
| 5 | `==`, `!=`, `<`, `<=`, `>`, `>=` | none |
| 6 | `&` | left |
| 7 | `:` | left |
| 8 | `+`, `-` | left |
| 9 | `*`, `/` | left |
| 10 | `@` | left |
| 11 | unary `-` | right |

Every binary operator except the comparisons is left-associative, so `a - b - c` is `(a - b) - c`.

`:` binds more loosely than the arithmetic operators, so both of its operands can be computed without parentheses. `C4 + 7:1/2` is `(C4 + 7):(1/2)`. `@` binds more tightly than every other binary operator, so `bass@square * 4` is `(bass@square) * 4`. As a consequence, the waveform of a step is written before its duration, as in `C4@square:1`, or with parentheses, as in `(C4:1)@square`.


The prefix operators and the conditional are right-associative: `not not a` is `not (not a)`, and the `else` branch of a conditional extends as far to the right as possible, so `if a then b else if c then d else e` nests the second conditional in the `else` branch of the first.

Comparisons are not associative. `a == b == c` and `1 < x < 2` are syntax errors, because the left-associative reading `(a == b) == c` compares a `Bool` to `c` and does not mean that the three values are equal.


## Typing

Cadence is **statically typed**. The semantic analyzer checks every expression before the program runs, so a type error is reported without playing or exporting anything.

- The parameters and the result of a function are annotated, as in `triad(root: Note) -> [Note] := ...`.
- The type of a name defined with `:=` is the type of its expression and is not written. `major := [0, 4, 7]` is a `[Int]`.
- There is a single implicit conversion. An `Int` is accepted where a `Fraction` is expected, so a duration of one beat is written `C4:1`. Nothing else is converted. A `Note` is not accepted where a `Step` is expected, so `loop([C4])` is a type error and `loop([C4:1])` is correct.
- The empty list `[]` has no type of its own. It takes the list type expected where it appears: the type of a parameter, the result type of a function, the other branch of a conditional, or the other elements of an enclosing list. `loop([])` is accepted because `loop` expects a `[Step]`. Where nothing gives it a type, as in `x := []` or `print []`, it is a type error.

The types are:

| Type | Values |
|------|--------|
| `Int` | Whole numbers, used for semitones, repetitions and tempos |
| `Fraction` | Exact fractions, used for durations in beats |
| `Bool` | `true` and `false` |
| `Note`, `Step`, `Loop`, `Waveform` | The musical types described in *Key concepts* |
| `[T]` | A list whose elements all have the type `T` |

### Numbers and booleans

A number is an `Int` or a `Fraction`. The operators on numbers and on `Bool` are:

- `+`, `-`, `*` and unary `-` compute on numbers. The result is an `Int` when every operand is an `Int`, and a `Fraction` otherwise.
- `/` divides two numbers and always gives a `Fraction` in lowest terms. `1/2` is a half and `4/2` is `2`. There is no integer division and no floating-point number, so durations are always compared exactly.
- `==`, `!=`, `<`, `<=`, `>` and `>=` compare two numbers and give a `Bool`. An `Int` can be compared with a `Fraction`, so `2 == 4/2` is `true`.
- `and`, `or` and `not` take `Bool` operands and give a `Bool`. Two `Bool` can also be compared with `==` and `!=`.

An operator is accepted only for the combinations of types listed here and in *Key concepts*. Any other combination, such as `C4 + G4` or `harmony & 3`, is a type error.

## Execution model

Cadence is **interpreted**. The implementation has five stages:

1. **Lexer**: converts the source text into tokens.
2. **Parser**: converts the tokens into an abstract syntax tree.
3. **Semantic analyzer**: resolves names and checks types.
4. **Interpreter**: evaluates the tree. A loop evaluates to a list of voices, each voice being an ordered list of steps.
5. **REPL**: reads a statement, evaluates it, and keeps the definitions from one line to the next.

A separate audio backend, outside the language stages, turns a loop into sound. It walks each voice, accumulates the step durations to find when each note starts, and renders the resulting flat list of notes (start, duration, pitch, waveform). Two statements use it:

- `export song at 120 to "file.wav"` writes a WAV file.
- `play song at 120` plays the loop directly, which makes the REPL usable as a small instrument. It relies on the audio player of the system.

## Example

```text
// The intervals of a major chord, in semitones
major := [0, 4, 7]

// A function that transforms a note into the three notes of a major triad
triad(root: Note) -> [Note] := [for i in major yield root + i]

// A function that transforms a list of degrees into a progression of chords,
// each chord being a step of four beats
progression(tonic: Note, degrees: [Int]) -> Loop :=
    loop([for d in degrees yield triad(tonic + d):4])

// A recursive function. An arpeggio climbing one octave per call
climb(root: Note, octaves: Int) -> Loop :=
    if octaves == 0 then loop([root:2])
    else loop([for n in triad(root) yield n:1]) + climb(root + 12, octaves - 1)

harmony := progression(C4, [0, 5, 7, 0])
bass    := loop([C2:1, _:1, C2:1/2, C2:1/2, _:1])@square
ending  := climb(C4, 2)@triangle
song    := (harmony & bass * 4) * 2 + ending

print triad(A3)
print [C4, E4, G4]:4
print harmony
print song
export song at 120 to "demo.wav"
```

Expected result:

```text
[A3, C#4, E4]
[C4, E4, G4]:4
<loop: 16 beats, 1 voice, 12 notes>
<loop: 40 beats, 2 voices, 55 notes>
exported demo.wav (40 beats at 120 bpm, 20.0 s)
```

`demo.wav` contains a I–IV–V–I progression in C major over a square-wave bass, played twice, followed by a rising arpeggio. The harmony and the bass are two voices. Each chord is held for four beats while the bass plays its own rhythm underneath.
