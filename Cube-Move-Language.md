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
    // - END slice (default=START slice + 1)
    range := (START=positive-integer dash)? END=positive-integer? FACE=(("r" | "u" | "f" | "l" | "d" | "b") | ("Rw" | "Uw" | "Fw" | "Lw" | "Dw" | "Bw"))

## Shortcuts

    // Single slice (range with END=START) defined by
    // - FACE
    // - START slice index which is counted from the base face one-based (default=1)
    slice := START=positive-integer? FACE=("R" | "U" | "F" | "L" | "D" | "B")

    // Single middle slice (range with START=(N+1)/2 and END=START) with corresponding frontside face ("M" and "E" backside)
    middle := "M" | "E" | "S"

    // Everything except outermost slices (range with START=2 and END=N-1) with corresponding frontside face ("m" and "e" backside)
    inlay := "m" | "e" | "s"

    // Everything (range with START=1 and END=N) with corresponding frontside face
    rotation := "x" | "y" | "z"

    shortcuts := slice | middle | inlay | rotation

## Block

    block := range | shortcuts

Writers should use defaults and shortcuts whereever possible following this priority order:
1. if single slice
   1. if middle => middle
   2. else => slice
2. if all except outside => inlay
3. if all slices => rotation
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

    // [A.B] == A' B A
    conjugate = "[" repetition-sequence "." repetition-sequence "]"

    // [A,B] == B' A' B A
    commutator = "[" repetition-sequence "," repetition-sequence "]"