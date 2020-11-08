# first step
## install
`
rustup target add wasm32-unknown-unknown
`

`
cargo install basic-http-server
`

## build
**inside project**

`
cargo build --target wasm32-unknown-unknown --release
`
## run
`
basic-http-server
`
open url http://127.0.0.1:4000
