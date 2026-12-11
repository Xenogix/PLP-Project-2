# PLP - Project 2 - Cadence

Cadence is a small programming language for writing musical loops, combining them, and exporting the result to a file.

## Implementation model

Cadence is **interpreted**. The implementation has five stages:

1. **Lexer**: converts the source text into tokens. 
2. **Parser**: converts the tokens into an abstract syntax tree.
3. **Semantic analyzer**: resolves names and checks types.
4. **Interpreter**: evaluates the tree. A loop evaluates to a list of voices, each voice being an ordered list of steps.
5. **REPL**: reads a statement, evaluates it, and keeps the definitions from one line to the next.

A separate audio backend, outside the language stages, turns a loop into sound. It walks each voice, accumulates the step durations to find when each note starts, and renders the resulting flat list of notes (start, duration, pitch, waveform):

- `export loop at tempo to "file.wav"` writes a WAV file.
- `play loop at tempo` plays the loop directly, which makes the REPL usable as a small instrument. It relies on the audio player of the system.

## Key concepts

Cadence has three musical types, each built from the previous one:

| Type | Made of | Meaning | Examples |
|------|---------|---------|----------|
| `Note` | a pitch and a waveform | **What is played**, and by which instrument | `C4`, `G#5`, `C2 @ square` |
| `Step` | a `[Note]` and a duration | What is struck **at one instant**, and for how long | `C4:1`, `[C4, E4, G4]:4`, `_:1/2` |
| `Loop` | a list of voices, each voice being a `[Step]` | A piece of music | `line([C4:1, E4:1])` |

- **Note**. A note has no duration. Adding an integer to a note transposes it by that many semitones and keeps its waveform. `C4 + 7` is `G4`. A note literal uses the `sine` waveform; `C2 @ square` is the same pitch played by a square wave.

- **Step**. The `:` operator gives a duration, in beats, to a note or to a list of notes. A step with one note is a single note. `C4:1` is a C4 held for one beat. A step with several notes is a chord, and all its notes last the same time. `[C4, E4, G4]:4` is a C major chord held for four beats. A step with no notes is a rest. `_` is the empty list of notes, so `_:1` is a rest of one beat. A rest is therefore not a note.
 
- **Loop**. A loop is a piece of music with a duration. It is stored as a list of voices. Inside a voice, the order of the steps is the order in which they are played. Each step starts when the previous one ends. The voices of a loop all start together and all have the same total duration, which is the duration of the loop. Two voices may divide that duration differently, which is how polyrhythms and held notes under a melody are written.

  A voice is not a type of the language. A program never names or handles a voice, only loops. Voices only appear as the result of the three ways to build a loop. `line` makes a loop with one voice, `&` stacks voices, and `+` extends them.

### Waveforms

A fourth type, `Waveform`, has four values: `sine`, `square`, `saw` and `triangle`. The `@` operator assigns a waveform:

- `note @ w` returns the note played with the waveform `w`.
- `loop @ w` returns a copy of the loop in which every note uses the waveform `w`.

A waveform is an ordinary value, so it can be bound to a name or passed to a function.

### Loop algebra

- `a & b` plays `a` and `b` **together**: both start at the same time. Its duration is the longer of the two; the shorter loop is followed by a rest.
- `a + b` plays `a` **then** `b`: `b` starts when `a` ends. Its duration is the sum of the two.
- `a * n` repeats `a` `n` times: `a + a + ... + a`.

Every operator keeps the rule that all the voices of a loop have the same duration. Where a voice would be shorter, it is completed with a rest.

### Standard library

- `line(steps: [Step]) -> Loop` builds a loop with a single voice that plays the steps one after the other.

## Example

```text
# The intervals of a major chord, in semitones
major := [0, 4, 7]

# A function that transforms a note into the three notes of a major triad
triad(root: Note) -> [Note] := [for i in major yield root + i]

# A function that transforms a list of degrees into a progression of chords,
# each chord being a step of four beats
progression(tonic: Note, degrees: [Int]) -> Loop :=
    line([for d in degrees yield triad(tonic + d):4])

# A recursive function. An arpeggio climbing one octave per call
climb(root: Note, octaves: Int) -> Loop :=
    if octaves == 0 then line([root:2])
    else line([for n in triad(root) yield n:1]) + climb(root + 12, octaves - 1)

harmony := progression(C4, [0, 5, 7, 0])
bass    := line([C2:1, _:1, C2:1/2, C2:1/2, _:1]) @ square
ending  := climb(C4, 2) @ triangle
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
