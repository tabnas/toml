.PHONY: all build test clean embed build-ts build-go test-ts test-go clean-ts clean-go publish-go tags-go tidy-go reset build-rs test-rs clean-rs

all: build test

build: build-ts build-go build-rs

test: test-ts test-go test-rs

clean: clean-ts clean-go clean-rs

# Embed ../toml-grammar.jsonic into src/toml.ts and ../go/toml.go.
embed:
	node embed-grammar.js

# TypeScript
build-ts:
	npm run build

test-ts:
	npm test

clean-ts:
	rm -rf dist dist-test

# Go
build-go: embed
	cd ../go && go build ./...

test-go:
	cd ../go && go test ./...

clean-go:
	cd ../go && go clean -cache

# Rust (the crate in ../rs; its dependencies come from crates.io)
#
# `embed` first, as build-go has it and as npm's own `build` script gives
# build-ts. rs/src/lib.rs carries the grammar as GRAMMAR_TEXT, the same
# jsonic text the other two embed, and the crate parses it at load; so
# without this, a focused build after an edit to ../toml-grammar.jsonic
# compiles the previous text and succeeds. The drift tripwire is a test,
# and a build target does not run it.
build-rs: embed
	cd ../rs && cargo build --all-targets

test-rs:
	cd ../rs && cargo test --all-targets && cargo test --doc
	cd ../rs && cargo clippy --all-targets --all-features -- -D warnings

clean-rs:
	cd ../rs && cargo clean

# Publish Go module: make publish-go V=0.1.1
publish-go: test-go
	@test -n "$(V)" || (echo "Usage: make publish-go V=x.y.z" && exit 1)
	perl -i -pe 's/^const VERSION = ".*"/const VERSION = "$(V)"/' ../go/toml.go
	git add ../go/toml.go
	git commit -m "go: v$(V)"
	git tag go/v$(V)
	git push origin main go/v$(V)
	if command -v gh >/dev/null 2>&1; then gh release create go/v$(V) --title "go/v$(V)" --notes "Go module release v$(V)"; fi

tidy-go:
	cd ../go && go mod tidy

tags-go:
	git tag -l 'go/v*' --sort=-version:refname

reset:
	npm run reset
	cd ../go && go clean -cache
	cd ../go && go build ./...
	cd ../go && go test -v ./...
