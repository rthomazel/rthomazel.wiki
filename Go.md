# Go

## Installing private repos as packages

update `~/.gitconfig` with
```
[url "ssh://git@github.com/"]
      insteadOf = https://github.com/
```
run `go env -w GOPRIVATE=github.com/eleanorhealth/*` and add to shell init file `export GOPRIVATE=github.com/eleanorhealth/*`
run `ssh-keyscan github.com > ~/.ssh/known_hosts`
try to run `go mod download "github.com/eleanorhealth/member-server@<latest commit on main>"` and see if you get no errors, if so, run `go get "github.com/eleanorhealth/member-server@<latest commit on main>"` to add the package

### notes

omitting the commit hash doesn't work
ssh-key add may be needed on mac, it will prompt you for password
code must be merged to main

## unit testing with coverage

```sh
go get golang.org/x/tools/cmd/cover
go test -race -coverprofile=.coverage path/to/package
go tool cover -html=.coverage
```

with blackbox testing
```sh
go test -race -coverprofile=.coverage -coverpkg=path/to/package path/to/package/test
go tool cover -html=.coverage
```
