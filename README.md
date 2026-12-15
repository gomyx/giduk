# giduk

giduk: point it at your Dockerfiles, get a list of label schema findings, nothing more.

giduk - label schema for Dockerfiles, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/giduk/releases)
- [Wiki](https://github.com/gomyx/giduk/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/giduk
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m giduk sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, a .dockerignore file controls what reaches the build context.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
giduk [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
giduk [repair] instruction #2: a .dockerignore file controls what reaches the build context
giduk [repair] instruction #3: build arguments declared before FROM are only visible to FRO
giduk [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- main: work in progress.
