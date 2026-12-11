# PLP - Project 2 - Cadence

Cadence is a small programming language for writing musical loops, combining them, and exporting the result to a file.

## Implementation model

Cadence is **interpreted**. The implementation has five stages:

1. **Lexer**: converts the source text into tokens. 
2. **Parser**: converts the tokens into an abstract syntax tree.
3. **Semantic analyzer**: resolves names and checks types.
4. **Interpreter**: evaluates the tree. A loop evaluates to a flat list of notes, each with a start, a duration, a pitch and a waveform.
5. **REPL**: reads a statement, evaluates it, and keeps the definitions from one line to the next.

A separate audio backend, outside the language stages, turns the flat list of notes into sound:

- `export loop at tempo to "file.wav"` writes a WAV file.
- `play loop at tempo` plays the loop directly, which makes the REPL usable as a small instrument. It relies on the audio player of the system.

## Example

```text
# The intervals of a major chord, in semitones
major := [0, 4, 7]

# A function that transforms a note into the three notes of a major triad
triad(root: Note) -> [Note] :=
    [for i in major yield root + i]

# A function that transforms a list of degrees into a progression of chords
progression(tonic: Note, degrees: [Int]) -> Loop :=
    seq([for d in degrees yield chord(triad(tonic + d))])

# A recursive function. An arpeggio climbing one octave per call
climb(root: Note, octaves: Int) -> Loop :=
    if octaves == 0 then line([root:2])
    else line(triad(root)) + climb(root + 12, octaves - 1)

harmony := progression(C4:4, [0, 5, 7, 0])
bass    := square(line([C2, _, C2:1/2, C2:1/2, _]))
ending  := triangle(climb(C4, 2))
song    := (harmony & bass) * 2 + ending

print triad(A3)
print harmony
print song
export song at 120 to "demo.wav"
```

Expected result:

```text
[A3, C#4, E4]
<loop: 16 beats, 12 notes>
<loop: 40 beats, 55 notes>
exported demo.wav (40 beats at 120 bpm, 20.0 s)
```

`demo.wav` contains a I–IV–V–I progression in C major over a square-wave bass, played twice, followed by a rising arpeggio.

How to read it:

- `name := expr` defines a value, `name(params) -> Type := expr` defines a function.
- A `Note` is a pitch and a duration in beats. `C4` lasts one beat (a quarter note), `C4:1/2` half a beat, and `_` is a rest. `Note + Int` transposes by semitones and keeps the duration.
- Square brackets always build a list: `[C2, _, C2:1/2]` is a `[Note]`, and `[for x in xs yield e]` builds a list from another one.
- A `Loop` is only created by a function: `line` plays notes one after the other, `chord` plays them together.
- `a + b` plays two loops one after the other, `a & b` plays them together (the shorter one repeats), `a * n` repeats.
- `if c then a else b` chooses between two values.

Standard library functions used:

- `line(notes: [Note]) -> Loop` plays the notes one after the other.
- `chord(notes: [Note]) -> Loop` plays the notes together.
- `seq(loops: [Loop]) -> Loop` plays a list of loops one after the other.
- `sine`, `square`, `saw` and `triangle`, of type `(Loop) -> Loop`, return a copy of the loop in which every note uses that waveform. `line` and `chord` use `sine`.
