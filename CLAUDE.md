# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

All development tasks use `makem.sh` directly, or via `make` which delegates to it.

```bash
# Byte-compile
./makem.sh compile

# Run all linters
./makem.sh lint

# Individual linters
./makem.sh lint-checkdoc
./makem.sh lint-compile     # warnings treated as errors
./makem.sh lint-package
./makem.sh lint-indent

# Run all tests
./makem.sh test

# Run only ERT tests
./makem.sh test-ert

# Sandbox run (clean Emacs config, installs deps automatically)
./makem.sh --sandbox test

# First-time sandbox setup (installs deps and linters into sandbox dir)
./makem.sh --sandbox=/tmp/plz-sandbox --install-deps --install-linters test

# Interactive Emacs with project files loaded
./makem.sh interactive
```

Tests require a running httpbin instance on `localhost:80`. The easiest way:

```bash
docker run -d -p 80:80 kennethreitz/httpbin
```

The variable `plz-test-uri-prefix` in `tests/test-plz.el` controls the base URL (defaults to `http://localhost`).

## Architecture

`plz.el` is a single-file HTTP library. No external Emacs dependencies -- only `curl` is required at runtime.

### Request flow

1. `plz` (public) builds a curl config string and spawns a curl subprocess via `make-process`, piping the config (headers, URL, method, body, etc.) to curl's stdin via `--config -`. A separate pipe process captures stderr.
2. Callbacks (`:then`, `:else`, `:finally`) and metadata are stored as process properties (`:plz-then`, `:plz-else`, etc.) rather than buffer-local variables -- this is intentional for reliability.
3. `plz--sentinel` fires on process exit. For async requests it schedules `plz--respond` via `run-at-time 0` (so user callbacks don't run inside the sentinel, avoiding Emacs's 2-second penalty for errors in sentinels). For sync requests it calls `plz--respond` directly.
4. `plz--respond` parses the raw HTTP response in the process buffer: skips proxy headers (`plz--skip-proxy-headers`), skips redirect headers (`plz--skip-redirect-headers`), checks the status code, then calls the appropriate `:plz-then` lambda which was prebuilt in `plz` to handle the `:as` dispatch.
5. For sync requests, `plz` spins on `accept-process-output` and reads `:plz-result` from the process. There's a deliberate hack: if the result is still the sentinel `:plz-result` value after the loop, the sentinel is called manually (workaround for an Emacs process-handling bug).

### Key design decisions

- Curl arguments are passed via stdin (`--config -`), not the command line, so headers/URLs are not visible in the process list.
- The `:plz-then` property is a closure pre-built around the `:as` value, not a dispatcher -- the `pcase` on `:as` runs at request time, not response time.
- Header keys are downcased and interned when parsed (`plz--headers`), so lookups use `alist-get` with symbol keys.
- `plz-debug` is a compile-time macro: it expands to actual debug output only when `warning-minimum-log-level` is `:debug` at expansion time, otherwise expands to `(ignore ...)`.

### Queue system

`plz-queue` / `plz-run` / `plz-clear` sit on top of `plz`. The queue wraps user callbacks (`:then`, `:else`) to decrement the active count and re-call `plz-run` after each completion, maintaining the concurrency `limit`. The queue is a doubly-linked list of `plz-queued-request` structs.

### Error hierarchy

```
plz-error          (base -- use this in condition-case)
  plz-curl-error   (deprecated, kept for compatibility until v0.10)
  plz-http-error   (deprecated, kept for compatibility until v0.10)
```

### Test structure

`tests/test-plz.el` uses ERT. The macro `plz-deftest` expands each test into two variants: one forcing HTTP/1.1, one forcing HTTP/2, by appending `--http1.1` or `--http2` to `plz-curl-default-args`.

## Contributing

This package is part of GNU ELPA / GNU Emacs. Patches over a few lines require FSF copyright assignment. Contact `emacs-devel@gnu.org` for the assignment form.
