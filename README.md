# nahkarele

**▶ [Live demo](https://nahkarele.invinite.tech)**

[![The word nahkarele beside two pixel-art scenes, a worker at a rubber boot conveyor and an office desk between two AIs](static/og.jpg)](https://nahkarele.invinite.tech)

A short browser game about being the human in an automated process. _Nahkarele_ (Finnish,
"leather relay") is an old term for a person placed there to pass along what the machine already
knows. The 2026 edition is the _meat proxy_, the human between two AI agents.

You can work either job for a week:

- **1978 · kumitehdas.** Rubber boots stop at your gate one by one. Stamp the defective
  ones, pass the rest, before the queue backs up and boots fall on the floor. Work fast and
  the belt speeds up. After you, TÄ'h (a tape-drive computer with an x-ray) re-checks every
  boot. By Friday the factory makes phones. Five days, a performance review each day,
  graded 4–10.
- **2026 · software specialist.** A desk between AI #1 and AI #2. Every message between them
  crosses your desk for approval, then a calculation, then a sum, then just an OK button.
  They act on it anyway. By Friday a brain in a jar has the desk.

Output is identical whatever you do. Salary accrues regardless.

## Develop

```sh
yarn install
./install-hooks.sh   # pre-commit runs yarn validate
yarn dev             # http://localhost:5173
yarn validate        # typecheck + lint + format + unit tests
yarn build           # static SPA in dist/
```

Yarn is included in the repository, and the Node version is in `.node-version`. The sprites are
drawn with [dab](https://github.com/eetu/dab). [CLAUDE.md](CLAUDE.md) describes how the code is
organised.

## Run your own

```sh
podman run --rm -p 8080:8080 ghcr.io/eetu/nahkarele:latest   # http://localhost:8080
```

The image is nginx serving the built page, without root. To build it yourself, run
`podman build -t nahkarele .` in the repository. All of its settings are optional:

| Variable                            | Effect                                                                                |
| ----------------------------------- | ------------------------------------------------------------------------------------- |
| `SITE_URL`                          | Your `https://` address. A link preview in a chat needs it to find the picture        |
| `LIWAN_SCRIPT_URL` + `LIWAN_ENTITY` | Counts visits with [Liwan](https://liwan.dev). Nothing is counted unless both are set |
