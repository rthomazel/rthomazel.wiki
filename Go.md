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

## Go routines and concurrency controls

To control, wait and signal termination of go routines a few methods exist in go.
The `context` package provides most of the primitives needed in most use cases.
A receive from `ctx.Done` in a `select` unblocks if the context has its deadline exceeded or has been cancelled.
`ctx.Error()` exposes the reason for closure, it is _not_ a way to propagate application errors.
`sync.WaitGroup` is used to synchronize the completion of go routines where the caller waits for all go routines to return.
A wait group can be used to wait on the main routine for all children to shutdown.
`golang.org/x/sync` contains tools for other less common use cases, most notably `errgroup`, it wraps wait group and context 
to provide a way to cancel a batch of work if any routine returns a non-nil error.

note:
- nil channels, `var c chan int`, are useless and cause panics if sent to or closed
- a `select` will block until a case is unblocked to run, but if the code running blocks for some external reason like 
a syscall, network request, long loop, infinite loop, the select does nothing to manage that.
The preferred way to handle is to pass a context, however, if the implementation doesn't support a context, it will need to use a return channel that may be closed by a racer to signal to the caller the routine has exceeded a timeout, and its output should be ignored.
- a `select` will not block a second time after being unblocked once, wrap the select in a `for` if that's desired.
- when using a done channel on a `select`, with the intention of returning, make that `case` the first
- receive from channels has a second form `val, ok := <- c` `ok` can be used to check if the channel is closed or not.
- channels can be ranged over to fill the buffer in concise syntax.
- omitting the size argument to `make(chan)` makes an unbuffered channel that requires synchronization, buffered channels store messages and do not block except when full.
- the preferred way to use `waitGroup.Done()` is with `defer`.
- use `sync.RWMutex` for concurrent read/write cases. 
- in general, avoid state on entities shared across routines; use `sync/atomic` if necessary.
- use `time.NewTicker` to execute a task periodically, receive from `ticker.C` in a `select`. `defer ticker.Close()`.
- use `time.After` to obtain a channel that sends once after the duration.
- a trick to send or receive using an unbuffered channel without blocking is to do it on a select with an open default case.
