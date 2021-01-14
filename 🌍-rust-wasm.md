# first step
## install
`
rustup target add wasm32-unknown-unknown
`

`
cargo install basic-http-server
`

copy https://github.com/WebAssembly/wabt/releases to disk and add **bin** path to windows

## build
**inside project**

`
cargo build --target wasm32-unknown-unknown --release
`

wasm-strip xx.wasm

## run
`
basic-http-server
`
open url http://127.0.0.1:4000
