## strings

```go
s := "abcd"
s[2] // byte, need type conversion
for _, t := range s // t is rune, need type conversion
t := s[:1] // "a" string and excludes [1]
t := s[1:] // "bcd" string and includes [1]
t := s[:1] + s[1+1:] // "acd" to slice [1] out add 1

r := 'r'
unicode.ToUpper(r) // R
```

## types

```go
type Ride struct { // Ride is a struct, as expected
type Ride = struct { // Ride is an alias for unnamed struct, cannot be receiver of methods
```