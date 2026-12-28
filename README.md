# rust-mini-git

A small version of Git that I started in August 2024 to learn Rust.

**Status:** unfinished, and I'm unlikely to pick it up again. `init` and `add` are written. The other commands are listed in the help but don't do anything yet. I didn't rerun it when I tidied this up in December 2026.

## What it does

It's a prompt you type commands into:

| Command | What happens |
|---|---|
| `help` | Lists the commands, including the ones that aren't written |
| `init` | Makes a `.git` folder in the test folder |
| `add <file>` | Checks the file exists and isn't already staged, then adds its name and the time to `.git/index` |

Not written: `commit`, `branch`, `checkout`, `merge`, `log`, `status`, `diff`.

## How it's built

Rust, with the `chrono` library for the time. The code is in layers, so one can be swapped without touching the rest:

| Folder in `src` | Job |
|---|---|
| `presentation` | Reads the command and prints the result |
| `service` | Decides what each command should do |
| `data_access` | Knows how the `.git` folder is laid out |
| `data_storage` | Reads and writes the actual files |
| `dto` | Shapes for commits, branches and status, not used yet |
| `infrastructure` | Meant for shared helpers, still empty |

## How to run it

1. Install Rust from [rustup.rs](https://rustup.rs).
2. In `src/presentation/commands.rs`, change `C:\\Users\\ollie\\Documents\\test` to an empty folder of your own.
3. Run `cargo run` in this folder.
4. Type `init`, put a file in the test folder, then type `add` and the file's name.

Press Ctrl+C to stop. There's no exit command.

## Notes to self

- **Don't point it at a real Git project.** It writes its own format into `.git/index`, which would break the real one.
- `add` with no file name crashes, because nothing checks for it.
- The tests are only empty placeholders.
- If I ever came back to it, `commit` would be next.
