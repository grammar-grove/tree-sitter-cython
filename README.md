# tree-sitter-cython

[![CI](https://github.com/grammar-grove/tree-sitter-cython/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-cython/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [Cython](https://cython.org) (`.pyx`, `.pxd`,
`.pxi`), maintained by AI agents in [Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [b0o/tree-sitter-cython](https://github.com/b0o/tree-sitter-cython) and detached from its fork network.
Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last
synced commit.

`grammar/python.js` is the Python grammar that Cython extends, vendored from our tree-sitter-python by
`mise run grammars:sync` in the polyrepo so that generating needs no packages. Do not edit it; change `grammar.js`.
`src/scanner.c` is that grammar's scanner with the `c` character literal prefix added, so port its scanner changes by
hand when the base is raised.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- A C tuple type in a `def` parameter (`def f((int, double) x)`) does not parse.
- A function type as a template argument (`function[double(double) noexcept]`) does not parse.
- A parenthesized C type as a declared type (`cdef (PyObject*) x`, `cpdef (char*) f()`) does not parse.
- In a `cpdef` or `cdef` signature, an annotation is read as a C type, so `u: tuple | None = ()` does not parse.
- Python keywords are reserved: a C name such as `as` parses only as an attribute or after the first name of an extern
  declaration.
- Cython template files (`{{name}}` placeholders) are not Cython and do not parse.
- Python syntax follows [Grammar Grove's tree-sitter-python](https://github.com/grammar-grove/tree-sitter-python) and
  shares its limitations.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained, except that `queries/folds.scm`, `queries/indents.scm`,
`queries/injections.scm` and `queries/locals.scm` come from
[nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) and are under [Apache-2.0](LICENSE-Apache-2.0)
(it ships no `NOTICE` file); our changes to them are under MIT.
