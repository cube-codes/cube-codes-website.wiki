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
    // - ANGLE which defines the number of 90° turns (default=1)
    // - DIRECTION which is either clockwise (nothing) or counterclockwise (prime) around the face (default=nothing)
    move := block ANGLE=positive-integer? DIRECTION=prime?
    move-sequence := move (whitespace move-sequence)*

## Structure

    repeatable-unit = block | group | commutator | conjugate
    repeated-unit := repeatable-unit positive-integer?="1" prime?=""
    sequence := "" | repeated-unit | repeated-unit whitespace sequence
    embedded-sequence = whitespace? sequence whitespace?

    // simple grouping together
    group = "(" embedded-sequence ")"

    // [A:B] == A B A'
    conjugate = "[" embedded-sequence ":" embedded-sequence "]"

    // [A,B] == A B A' B'
    commutator = "[" embedded-sequence "," embedded-sequence "]"

## Program

    simple-program = move-sequence
    complex-program = sequence