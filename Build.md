In order to build the project, you need to be on a Linux system (as there is no inotify on other systems) and have Rust installed.

# Rust

If you need to install Rust, execute this command with your user: 
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

If you already have Rust installed, it might be a good thing to update it to the latest version:
```
rustup update
```

# Compile

Compiling is pretty straightforward, just execute `cargo build --release` and you'll find the final executable at `target/release/rincron_mini`
