![rust-logo-blk](https://user-images.githubusercontent.com/10463138/89562672-9c39bb80-d81a-11ea-9e45-0fbaf8f60b2d.png)

# Performance
[https://nnethercote.github.io/perf-book/compile-times.html](https://nnethercote.github.io/perf-book/compile-times.html)
# HashMap
## create
```rust
let hash_map = [("Norway", 100), ("Denmark", 50)].iter().cloned().collect();
```
```rust
let mut hash_map = HashMap::new();
hash_map.insert("Norway", 100);
hash_map.insert("Denmark", 50);
```
## get value
```rust
match hash_map.get("Norway"){
    Some(value) => {value.....}
    _ => ()
}
```

## set value
```rust
*hash_map.get_mut("Norway").unwrap() += 1 
```

# div
## fancy println
```rust
println!("text {:#x?}", var);
```
## bit mask
```rust
let bit_mask=0b0000_1011_1000_0000;
```
## ternary operation (kind of)
```rust
let x = if is_foo { foo } else { bar };
```
```rust
print!("{:0width$x} ",
    match size {
        1 => line[i - offs] as u32,
        2 => u16::from_le_bytes(slice.try_into().unwrap()) as u32,
        4 => u32::from_le_bytes(slice.try_into().unwrap()) as u32,
        _ => {
            panic!("invalid size");
        }
    },
    width = size * 2
);
```
## split string in code without getting newline
```rust
let very_long_text = Lorem Ipsum is simply dummy text  \
                     of the printing and typesetting industry;
```
## number as f32
number as _ (works also)

## more debug output
```
set RUST_BACKTRACE=1 or set RUST_BACKTRACE=full
cargo run
```
