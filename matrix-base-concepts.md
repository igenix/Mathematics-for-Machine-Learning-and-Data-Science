# Echelon form

## Etymology & Meaning

Came from French `échelon`, meaning:
- step
- stair
- a rung of a ladder

Military meaning:
An echelon formation is where units are like staircase → each one slight behind and to the side.

Useful mental picture:

| step 1 | x |   |   |   |
|--------|---|---|---|---|
| step 2 |   | x |   |   |
| step 3 |   |   | x |   |
| step 4 |   |   |   | x |
---

# Singularity

## Etymology & Meaning

The term comes from Latin `singularis`, meaning:
- single
- unique

In mathematics, it evolved to mean something exceptional, where usual rules fail.<br>

## Mental model
If something is truly unique, it stands apart from everything else.<br>
Because it stands apart, it is exceptional (e.g. `f(x) = 1 / x`, when x = 0)

```
single
   ↓
one of a kind
   ↓
stands apart
   ↓
unusual
   ↓
exceptional
   ↓
(math) a case where the normal theory doesn't apply
```

## Singular / non-singular transformation

A singular matrix loses information during the transformation; a non-singular matrix preserves all information.

A matrix acts like a `A * x = b` function, where:
- x → input vector
- A → transformation (the matrix)
- b → output vector

```
Before                              After

            y                                     y
            ↑                                     ↑
   B(1,5) • │                                     │
            │                                     │
            │                                     │
   A(1,1) • │                                     │
────────────┼────────────→ x      ────────────●───┼────────────→ x
            │                                 ↑
                                                A and B
                                              become the
                                              same point (1,0)
```

> [!WARNING]
> The y-dimension information is collapsed. Different input points map to the same output point.<br> 
> Transformation can not be reversed. Matrix is `singular`.


```
Before                              After

            y                                     y
            ↑                                     ↑
      •     │     •                        •      │   •
            │                                  •  │
      •     │     •                    •          │
────────────┼────────────→ x      ────────────────┼────────────→ x
      •     │     •                          •    │         
            │                                     │           •
      •     │     •                 •          •  │   
```

> [!NOTE]
> Every output point corresponds to exactly one input point, so the transformation is reversible.<br>
> Matrix is `non-singular`.
---

# Determinant

## Mental model

The matrix describes how space is transformed.
The determinant is the scale factor of transformation.

## Characteristics
| Determinant   | Meaning                                                  |
|---------------|----------------------------------------------------------|
| **Positive**  | Keeps orientation                                        |
| **Negative**  | Flips orientation                                        |
| **Magnitude** | How much the area (2D) or volume (3D) is scaled          |
| **Zero**      | Crushes space so information is lost (`singular` metrix) |

## Formula

### 2x dimension:
```
    --   --
A = | a b |
    | c d |
    --   --
    
det(A) = ad - bc
```
### 3x dimension:
```
    ---   ---
A = | a b c |
    | d e f |
    | g h i |
    ---   ---
    
det(A) = aei + bfg + cdh - ceg - bdi - afh
```
---