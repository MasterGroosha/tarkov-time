# Escape from Tarkov: Real time to Tarkov's ingame time

## https://mastergroosha.github.io/tarkov-time/

Shows the current and upcoming ingame times in Escape from Tarkov.

This is a fork of [adamburgess/tarkov-time](https://github.com/adamburgess/tarkov-time). The original site and desktop app were created by [Adam Burgess](https://github.com/adamburgess), all credit goes to him.

Built with Preact + Tailwind, deployed on GitHub Pages.

Want to use this in your own program? The time logic is about 30 lines in [src/time.ts](src/time.ts).

## Windows program

There is also a very minimal desktop application that shows the two times, written in Rust. This fork has no prebuilt downloads, so build it yourself:

```
cd desktop-app
cargo build --release
```
