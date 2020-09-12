# Syntax

## Helpers

    positive-integer := [1-9][0-9]*
    dash := "-"
    prime := "'"
    whitespace := (" " | "\t" | "\n" | "\r")+

## Range

    // amount of adjected slices [#1; #2] counted from the outmost slice
    range := (positive-integer dash)?="1-" positive-integer?="2" (("f" | "r" | "u" | "b" | "l" | "d") | ("Fw" | "Rw" | "Uw" | "Bw" | "Lw" | "Dw"))

## Shortcuts

    // single slice: #-1 block
    slice := positive-integer?="1" "F" | "R" | "U" | "B" | "L" | "D"

    // single middle slice (angle-aligned to frontside faces) and nothing on even edge length cubes
    middle := "S" | "M" | "E"

    // everything except outermost slices (angle-aligned to frontside faces): 2-(N-1) block
    inlay := "s" | "m" | "e"

    // everything: 1-N block (angle-aligned to frontside faces)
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

    move := block positive-integer?="1" prime?=""
    move-sequence := move | move whitespace move-sequence

The prime acts like a minus sign.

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