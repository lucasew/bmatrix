# bmatrix

Port em [Blood](https://github.com/anomalyco/blood) do clássico
[cmatrix](https://github.com/abishekvashok/cmatrix) (Chris Allegretta e Abishek V Ashok).

O projeto é um pacote Blood (`namespace bmatrix`) com:

- `matrix.blood` — simulação das colunas/streams (scroll novo e old-style), RNG
  determinístico, charset ASCII/kana/console, renderização em `terminal.Grid`
  (cabeça branca, corpo colorido, bold, rainbow, lambda, mensagem central) e testes.
- `main.blood` — parsing dos flags do cmatrix, teclado interativo, tratamento de
  resize via `pkg/terminal` e loop de renderização com diff de células.
- `package.blood` / `package.lock` — manifesto e dependências (`terminal`, `ui.tokens`).

## Ferramentas via mise

`mise.toml` fixa:

- Blood `0.0.28` (`github:anomalyco/blood`)
- Zig `0.15.2`

```sh
mise install
mise exec -- blood --version
mise exec -- zig version
```

O Blood compila usando `zig cc` através de `scripts/zig-clang` (já configurado
em `BLOOD_CC` no `mise.toml`). O wrapper traduz poucos flags do driver do Blood
que o `zig cc` não aceita (`--`, target sem `unknown`, `-march=x86-64-v3`,
`--push-state`/`--pop-state` do linker). Nenhum Clang externo é necessário.

```sh
mise run ci        # check + lint + test + build nativo
mise run preview   # binários snapshot do GoReleaser (linux amd64/arm64, darwin arm64)
mise run release -- next
```

Ou diretamente:

```sh
mise exec -- blood check
mise exec -- blood lint
mise exec -- blood test
mise exec -- blood test --engine vm
mise exec -- blood build main.blood -o bmatrix
./bmatrix
```

O build por plataforma fica na task `build:target`; o `.goreleaser.yaml` apenas
orquestra a matriz e chama essa task via hook. O workflow `Autorelease` roda CI
e snapshot preview em PR/main e publica o release no `workflow_dispatch`.

## Uso

```
Usage: bmatrix -[abBcfhlsmVxk] [-u delay] [-C color] [-t tty] [-M message]
 -a: Asynchronous scroll
 -b: Bold characters on
 -B: All bold characters (overrides -b)
 -c: Use Japanese characters as seen in the original matrix
 -f: Force the linux $TERM type to be on
 -l: Linux mode (uses matrix console font)
 -L: Lock mode
 -o: Use old-style scrolling
 -h: Print usage and exit
 -n: No bold characters (overrides -b and -B, default)
 -s: "Screensaver" mode, exits on first keystroke
 -x: X window mode, use if your xterm is using mtx.pcf
 -V: Print version information and exit
 -M [message]: Prints your message in the center of the screen
 -u delay (0 - 10, default 4): Screen update delay
 -C [color]: green, red, blue, white, yellow, cyan, magenta, black
 -r: rainbow mode
 -m: lambda mode
 -k: Characters change while scrolling
 -t [tty]: Set tty to use
```

Teclas: `q`/Ctrl-C sai, `a` async, `b`/`B`/`n` bold, `0`-`9` delay, `r` rainbow,
`m` lambda, `p`/`P` pausa, `!@#$%^&` trocam a cor, `L` trava, `s` é screensaver.
