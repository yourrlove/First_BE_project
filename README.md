# First_BE_project

Early Node.js practice project: a CLI that sorts files into folders by type, name,
size or modified date.

## How it works

You pass a file or folder path (it must start with `./`) plus optional flags; each
flag moves the file into a matching folder, chained in the order given.

| Flag | Groups files by |
|---|---|
| `--type` | file extension — image, text, bash, ... (`modules/handle_type.js`) |
| `--name` | first letter of the file name — A–D, E–H, I–L, ... (`modules/handle_name.js`) |
| `--size` | file size buckets — KB / MB, "Verybig", ... (`modules/handle_size.js`) |
| `--modify` | creation/modification date — "This year", "Last year", ... (`modules/handle_modify.js`) |

- `index.js` — entry point; parses argv with `yargs`
- `modules/check_input.js` — validates the path exists and input is well-formed
- `modules/handle_input.js` — reads the file or directory and dispatches to the handlers
- `modules/create_folder.js` — creates the target folder and moves the file
- `reset.js` — appends the original and new paths to `reset_file/paths.txt` so moves can be undone
- `folder/` — sample files used for testing

## Run

```bash
npm install
node index.js ./folder --type
```

> Practice code: `index.js` requires `./check_input` / `./handle_input` while the
> modules live in `modules/`, so the `require` paths need fixing (or copy the
> modules next to `index.js`) before it runs from the repo root.

## Stack

Node.js, JavaScript, `yargs`.

## License

MIT
