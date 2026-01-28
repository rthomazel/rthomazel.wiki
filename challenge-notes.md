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

## slices

```go
make([]int, 5) // [0,0,0,0,0] useful to reassign each index in loop
make([]int, 5, 5) // same as above
make([]int, 0, 5) // [] useful to append
mycp := make([]int, len(orig)) // works as expected
copy(mycp, orig)
mycp := make([]int, 0, len(orig)) // mycp has length 0
copy(mycp, orig)
```

## logs

```go
fmt.Printf("hello world\n") // best all around log
fmt.Printf("too hot %t\n", temp > 28) // %t - bool
fmt.Printf("age %d\n", 18)
fmt.Printf("hello %s\n", "world")
fmt.Printf("hello list: %v\n", []int{1,2}) // [1,2 ] readable, generic
fmt.Printf("hello list: %#v\n", []int{1,2}) // []int{1,2} includes the type
```