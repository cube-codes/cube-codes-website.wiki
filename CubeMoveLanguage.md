# Syntax

## Helpers

    positive-integer := [1-9][0-9]*
    non-negative-integer := [0-9][0-9]*
    dash := "-"
    prime := "'"
    whitespace := (" " | "\t" | "\n" | "\r" | "_")+

## Range

    // Amount of adjected slices defined by
    // - FACE
    // - START slice index which is counted from the base face one-based (default=1)
    // - slice COUNT (default=2)
    range := (START=positive-integer dash)? COUNT=non-negative-integer? FACE=(("r" | "u" | "f" | "l" | "d" | "b") | ("Rw" | "Uw" | "Fw" | "Lw" | "Dw" | "Bw"))

## Shortcuts

    // Single slice (range with COUNT=1) defined by
    // - FACE
    // - START slice index which is counted from the base face one-based (default=1)
    slice := START=positive-integer? FACE=("R" | "U" | "F" | "L" | "D" | "B")

    // Single middle slice (range with START=(N+1)/2 and COUNT=N%2) with corresponding frontside face
    middle := "M" | "E" | "S"

    // Everything except outermost slices (range with START=2 and COUNT=N-2) with corresponding frontside face
    inlay := "m" | "e" | "s"

    // Everything (range with start=1 and count=N) with corresponding frontside face
    rotation := "x" | "y" | "z"

    shortcuts := slice | middle | inlay | rotation

## Block

    block := range | shortcuts

Writers should use defaults and shortcuts whereever possible following this priority order:
1. if all slices => rotation
2. if single slice
   1. if middle => middle
   2. else => slice
3. if all except outside => inlay
4. else => range

## Move

    // Move of a block with
    // - ANGLE which defines the number of 90° turns clockwise around the face (default=1)
    // - INVERTED which inverts the ANGLE when set (default=not-set)
    move := block ANGLE=non-negative-integer? INVERTED=prime?
    move-sequence := whitespace? move? (whitespace move-sequence)* whitespace?

## Repetition

    // Repetition of commands with
    // - ANGLE which defines the number of 90° turns clockwise around the face (default=1)
    // - INVERTED which inverts the ANGLE when set (default=not-set)
    repetition := (block | group | conjugate | commutator) ANGLE=non-negative-integer? INVERTED=prime?
    repetition-sequence := whitespace? repetition? (whitespace repetition-sequence)* whitespace?

    // Simple grouping together
    group = "(" repetition-sequence ")"

    // [A:B] == A B A'
    conjugate = "[" repetition-sequence ":" repetition-sequence "]"

    // [A,B] == A B A' B'
    commutator = "[" repetition-sequence "," repetition-sequence "]"