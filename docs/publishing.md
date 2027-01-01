# Publishing a mod

Your mod gets a GitHub repository of its own. Each time you publish a
version there, GitHub packs the mod by itself. One line in katalogos then
makes it show up in the eidos launcher.

There are two ways to do it, with the same result:

- **[On the GitHub website](#on-the-github-website)**: no programs to
  install, no commands.
- **[With commands](#with-commands)**: for those who use git.

## Before you start

You need the **mod folder**: the folder with `eidos_mod.txt` in it. If you
made the mod with kenon, that is your whole project folder.

Open `eidos_mod.txt` in a text editor and check these lines:

```
name = My Mod
description = What the mod does, in a sentence or two.
author = your name
version = 1.0.0
```

- `description` is required.
- `version` has three numbers. It must be the same as the version you
  publish.
- A mod for only some of the games says which: `games = black2 white2`. The
  names are `black`, `white`, `black2` and `white2`. Without such a line the
  mod is for Black and White.

The other lines are in [mod-json.md](mod-json.md#the-manifest-keys-the-index-reads).

Never upload a ROM.

---

## On the GitHub website

You need a [GitHub account](https://github.com/signup) and a computer.

### 1. Make the repository

1. Open [github.com/new](https://github.com/new).
2. Type a name under **Repository name**, for example `my-mod`.
3. Choose **Public**. The launcher cannot read a private one.
4. Turn on **Add README**.
5. Press **Create repository**.

### 2. Upload the mod

1. On your computer, rename your mod folder to `mod`.
2. On the repository's page, press **Add file**, then **Upload files**.
3. Drag the **folder** `mod` into the page. Not the files inside it: the
   folder itself.
4. Wait until all files are listed, then press **Commit changes**.

GitHub takes 100 files at a time. If your mod has more, do it in several
rounds: make a folder `mod` with only a part of the files in it, each in the
same subfolder as before, and upload that. What is there already stays.

**Check it:** the repository's page now shows a folder `mod`. Open it.
`eidos_mod.txt` must be right there, not one folder deeper.

### 3. Add the release file

This file tells GitHub to pack your mod. You only do this once.

1. On the repository's page, press **Add file**, then **Create new file**.
2. Type this as the name, with the dot at the start:

   ```
   .github/workflows/release.yml
   ```

3. Paste this into the big box:

   ```yaml
   name: release
   on:
     push:
       tags: ["v*"]
   permissions:
     contents: write
   jobs:
     release:
       uses: Project-Holon/katalogos/.github/workflows/build-mod.yml@main
   ```

4. Press **Commit changes**, and again in the window that opens.

### 4. Publish a version

1. On the repository's page, press **Releases** on the right, then **Create
   a new release**.
2. Press **Select tag**, type `v1.0.0` and press **Create new tag**. It is
   the version from `eidos_mod.txt` with a `v` in front.
3. Type a title, and what is new if you like.
4. Press **Publish release**.

GitHub now packs the mod, which takes one to three minutes. Reload the
release's page: when **mod.bw** and **mod.json** are listed under
**Assets**, it worked. If they do not come, see
[When it fails](#when-it-fails).

### 5. Put it in the launcher's list

You only do this once.

1. Open [index.json](https://github.com/Project-Holon/katalogos/blob/main/index.json)
   in katalogos and press the pencil (**Edit this file**). GitHub offers to
   make a copy for you, a fork: accept.
2. Add a line for your mod after the last one, and a comma at the end of the
   line before it:

   ```json
       { "repo": "someone/some-mod" },
       { "repo": "your-name/my-mod", "tags": ["quality of life"] }
   ```

   The tags decide where the mod stands in the launcher. Take one to three
   from [this list](../README.md#the-index).
3. Press **Commit changes**, then **Propose changes**, then **Create pull
   request**, twice.

Once it is accepted, your mod is in the launcher.

### A new version

1. Change `version` in `eidos_mod.txt`, for example to `1.0.1`.
2. Upload the changed files as in step 2. Files with the same name are
   replaced.
3. Publish a version as in step 4, with the new number: `v1.0.1`.

katalogos needs no change: the launcher finds the new version by itself.

---

## With commands

### 1. The repository

```
my-mod/
  mod/
    eidos_mod.txt
    (every other file of the mod folder)
  .github/workflows/release.yml
  README.md
  LICENSE
```

Copy the whole mod folder into `mod/`, with the game files in `a/` and the
tables in `eidos/`. The release packs only this folder, so a file outside it
is not in the mod.

`.github/workflows/release.yml`:

```yaml
name: release
on:
  push:
    tags: ["v*"]
permissions:
  contents: write
jobs:
  release:
    uses: Project-Holon/katalogos/.github/workflows/build-mod.yml@main
```

Two settings, for mods that need them:

```yaml
    uses: Project-Holon/katalogos/.github/workflows/build-mod.yml@main
    with:
      mod-dir: path/to/the/mod/folder   # default: mod
      build: sh build.sh                # run before packing; clang and lld are
                                        # installed for it, to build a wasm module
```

```
git add .
git commit -m "My Mod 1.0.0"
git push
```

### 2. A release

```
git tag v1.0.0
git push origin v1.0.0
```

The workflow packs the folder into `mod.bw`, writes `mod.json`, checks both
and publishes the release `v1.0.0` with them. If the manifest has a
`version`, it must say `1.0.0` too.

### 3. The listing

Open a pull request on katalogos adding the repository to `index.json`, with
one to three [tags](../README.md#the-index):

```json
{ "repo": "you/my-mod", "tags": ["quality of life"] }
```

Its check reads the newest release's files as the launcher does. Later
releases need no change in katalogos.

### Trying it locally

With Rust installed, the tool the workflow uses (from
[morphe](https://github.com/Project-Holon/morphe)):

```
cargo install --git https://github.com/Project-Holon/morphe --tag v0.15.0 katalogos --locked
katalogos pack my-mod/mod --repo you/my-mod --version 1.0.0 --out dist
katalogos inspect dist/mod.json dist/mod.bw
```

---

## When it fails

Open the **Actions** tab of your repository and press the run with the red
cross. The reason is under **Annotations**.

| It says | What to do |
|---|---|
| No mod in this repository | The mod was not uploaded. Upload the folder `mod`. |
| The mod is in the wrong place | `eidos_mod.txt` is not right inside `mod`. Move the files there. |
| the manifest has no description = ... line | Add the line to `eidos_mod.txt`. |
| is not a version (x.y.z) | The tag needs three numbers: `v1.0.0`, not `v1.0`. |
| the manifest says version = ..., the release is ... | Make `version` in `eidos_mod.txt` and the tag the same. |
| the manifest's game = ... is not black, white, black2, white2 | Write the game's name like that: `black2`, not `Black 2`. |

**No run at all?** The release file is missing or has another name. It must
be `.github/workflows/release.yml`.

After a fix, publish again under a **new** number, for example `v1.0.1`. The
old tag keeps the files as they were.
