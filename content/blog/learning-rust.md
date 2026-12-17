+++
title = "Recommended Resources for Learning Rust"
date = 2026-12-17
description = "Use three free Rust resources to build a tiny log filter and understand borrowing."
draft = false
aliases = ["blog/test-post"]

[taxonomies]
tags = ["Rust", "Projects"]

[extra]
toc = true
+++

Suppose you have a log file and you only care about errors. Can you print those lines without copying each one into a new string? Here’s how to use three free Rust resources to answer that question.

<!-- more -->

## Overview

Start with [chapter 4 of The Rust Programming Language](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html). Pay attention to the difference between a `String`, which owns its text, and a `&str`, which borrows a slice of it.

Then try the move semantics exercises in [Rustlings](https://github.com/rust-lang/rustlings). Before you run each one, predict which variable owns the data at the end. If the compiler disagrees, look for the line where ownership changed hands.

## Build a log filter

Save this as `filter.rs` and run `rustc filter.rs && ./filter` in your terminal.

```rust
fn main() {
    let log = String::from("INFO ready\nERROR timeout\nINFO retrying");
    for line in log.lines() {
        if let Some(message) = line.strip_prefix("ERROR ") {
            println!("{message}");
        }
    }
}
```

You should see just `timeout`. Both `line` and `message` point into the original string. The loop can borrow that text because `log` stays alive until the end of `main`.

## Read the return type

Look up [strip_prefix in the standard library](https://doc.rust-lang.org/std/primitive.str.html#method.strip_prefix). Its return type, `Option<&str>`, tells you two things. The prefix might be missing, and a successful match gives you borrowed text. That’s why a single `if let` can skip the other lines and give you the message to print.

## Try it yourself

Add a line that says `INFO previous ERROR cleared`. It should stay silent. Now change the filter to print warnings as well as errors. Can you do it without allocating another `String`?
