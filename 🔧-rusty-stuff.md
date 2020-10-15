![rust-logo-blk](https://user-images.githubusercontent.com/10463138/89562672-9c39bb80-d81a-11ea-9e45-0fbaf8f60b2d.png)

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
## println
```rust
println!("text {:#x?}", var);
```