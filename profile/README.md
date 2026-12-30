<!-- markdownlint-disable-next-line MD041 -- logo floats before the H1 by design -->
<img height="96" align="right" src="https://raw.githubusercontent.com/zane-lang/logos/main/zane/zane.svg" alt="Zane logo" />

# Welcome to Zane 👋

**Zane** is a systems programming language that compiles to native code. Its
strict rules give the compiler enough information to make programs fast, and
Zane programs free memory deterministically, with no garbage collector and no
lifetime annotations.

New here? You only need to know some other programming language. The
[Learn pages](https://zane-lang.org/docs) take you from installing Zane to
writing your own programs.

## A first look

```zane
package hello;

import std.core$;

Unit main(console Console) {
	name String = String("Zane");
	console!print("Hello, \%name!");

	loop(3) {
		(i);
		console!print("Lap " + String(i));
	}
	return Unit();
}
```

This program prints `Hello, Zane!`, then `Lap 1`, `Lap 2` and `Lap 3`.
These parts of the syntax may look new:

- **A variable's name comes before its type.** `name String` declares a
  variable `name` of type `String`.
- **`!` marks a method call that may change the object before it.**
  `console!print(…)` may change `console`. A call with `:`, such as
  `list:size()`, only reads `list`.
- **`main` receives the console as a parameter.** The console is the
  program's standard output, and only code that receives it can write to it.

## Start here

1. **Install Zane**: the [install page](https://zane-lang.org/docs/install)
   covers Linux, macOS and Windows.
2. **Run your first program**: [Your first project](https://zane-lang.org/docs/first-project)
   creates, runs and changes a small project.
3. **Take the tour**: the [language tour](https://zane-lang.org/docs/tour)
   explains one topic at a time, with programs you can run.

Stuck, or confused by a page? [Getting help](https://github.com/zane-lang/.github/blob/main/SUPPORT.md)
lists where to ask. Questions from newcomers are welcome.

> [!NOTE]
> Zane is young. Its major version is still zero, so the language and its tools
> change between releases, and programs may need updates.

## Design philosophy

Zane gives inherited language design no special authority. **Existing languages are subjects to investigate, not templates to follow.** Every feature and restriction is expected to earn its place from first principles rather than from convention.

The design therefore makes deliberately strong claims. Strong claims are easy to falsify; when one breaks, the counterexample exposes a requirement the design was missing. Zane's own decisions are subject to the same treatment — nothing is preserved merely because we already designed it that way.

The longer reasoning, including the bets that survived and the bets that did not, lives in the [specification's design stories](https://github.com/zane-lang/spec/tree/main/stories).

## Repositories

| Repository | Contents |
| --- | --- |
| [**zane**](https://github.com/zane-lang/zane) | The `zane` command: create, build, run and test projects. |
| [**spec**](https://github.com/zane-lang/spec) | The language specification and its design stories. |
| [**compiler**](https://github.com/zane-lang/compiler) | `zanec`, the compiler that `zane` runs. |
| [**std**](https://github.com/zane-lang/std) | The standard library: numbers, text, lists, control flow, math, files, JSON, regular expressions and more. |
| [**docs**](https://github.com/zane-lang/docs) | The Learn pages: installation, first project, language tour and guides. |
| [**website**](https://github.com/zane-lang/website) | The website, [zane-lang.org](https://zane-lang.org). |
| [**zane-nvim**](https://github.com/zane-lang/zane-nvim) | Neovim support for Zane. |
| [**coda**](https://github.com/zane-lang/coda) | Coda, the configuration format of Zane's project files. |
| [**tree-sitter-coda**](https://github.com/zane-lang/tree-sitter-coda) | A Tree‑sitter grammar for Coda. |
| [**logos**](https://github.com/zane-lang/logos) | The Zane and Coda logos. |

## Get involved

Zane is an open project and contributions are welcome — issues, pull requests,
and discussion all help. Start with the [contributing guide](https://github.com/zane-lang/.github/blob/main/CONTRIBUTING.md)
and the [code of conduct](https://github.com/zane-lang/.github/blob/main/CODE_OF_CONDUCT.md),
then pick a repository above and dive in.
