# Syntax

## Helpers

    positive-integer := [1-9][0-9]*
    dash := "-"
    prime := "'"
    whitespace := (" " | "\t" | "\n" | "\r")+

## Range

    // Amount of adjected slices defined by
    // - FACE
    // - START slice index which is counted from the base face one-based (default=1)
    // - slice COUNT (default=2)
    range := (START=positive-integer dash)? COUNT=positive-integer? FACE=(("f" | "r" | "u" | "b" | "l" | "d") | ("Fw" | "Rw" | "Uw" | "Bw" | "Lw" | "Dw"))

## Shortcuts

    // Single slice (range with COUNT=1) defined by
    // - FACE
    // - START slice index which is counted from the base face one-based (default=1)
    slice := start=positive-integer? ("F" | "R" | "U" | "B" | "L" | "D")

    // Single middle slice (range with START=(N+1)/2 and COUNT=N%2) with corresponding frontside face
    middle := "S" | "M" | "E"

    // Everything except outermost slices (range with START=2 and COUNT=N-2) with corresponding frontside face
    inlay := "s" | "m" | "e"

    // Everything (range with start=1 and count=N) with corresponding frontside face
    rotation := "z" | "x" | "y"

    shortcuts := slice | middle | inlay | rotation

## Block

    block := range | shortcuts

Writers should use optionals and shortcuts whereever possible following this priority order:
1. rotation, inlay or if a single slice:
    1. middle
    2. slice
2. range

## Move

    // Move of a block with
    // - ANGLE which defines the number of 90° turns clockwise around the face (default=1)
    // - INVERTED which inverts the ANGLE when set (default=not-set)
    move := block ANGLE=positive-integer? INVERTED=prime?
    move-sequence := "" | move (whitespace move-sequence)*

## Structure

    repeatable = block | group | conjugate | commutator

    // Repetition of a repeatable with
    // - ANGLE which defines the number of 90° turns clockwise around the face (default=1)
    // - INVERTED which inverts the ANGLE when set (default=not-set)
    repetition := repeatable ANGLE=positive-integer? INVERTED=prime?
    sequence := "" | repetition (whitespace sequence)*

    // Simple grouping together
    group = "(" whitespace? sequence whitespace? ")"

    // [A:B] == A B A'
    conjugate = "[" whitespace? sequence whitespace? ":" whitespace? sequence whitespace? "]"

    // [A,B] == A B A' B'
    commutator = "[" whitespace? sequence whitespace? "," whitespace? sequence whitespace? "]"

## Program

    simple-program = move-sequence
    complex-program = sequence