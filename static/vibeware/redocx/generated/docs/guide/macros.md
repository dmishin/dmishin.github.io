# Macros and the standard library

redocx has simple macros: named snippets with parameters, expanded where they are used. They save repetition
and give house conventions a name. They are deliberately not a programming language: there are no conditionals,
loops or arithmetic, so any source can be compiled safely. For generated documents, write the source from a program
or a template engine such as Jinja: see [Generating documents](generating.md).

## Constants

```rdx
\let{product}{redocx Compiler}
\let{client}{\b{Acme Ltd}}

The \product was built for \client. The \product{}'s output is a Word file.
```

`\let{name}{text}` defines a command without parameters. Whitespace after it is kept, so `\product is` keeps its
space; `\product{}` ends the name where text follows directly.

## Macros

```rdx
\define{term}[see]{\style[Strong]{#body}\ix[see=#see]{#body}}

\define{box}[title="Note", color=#E8F0FA]{
  \table[style=none, widths=(1fr)]{
    \row[cant-split]{\cell[shading=#color]{
      \p[keep-with-next]{\b{#title}}

      #body
    }}
  }
}

A \term{queue} forms when arrivals outpace service.

\box[title="Remember"]{Queues grow without bound when the load exceeds 1.}
```

- `\define{name}[parameters]{definition}`. Parameters are named; `title="Note"` gives a default.
- Inside the definition, `#title` is a parameter's value and `#body` the body the macro is called with.
  Parameters work in text and as option values (`shading=#color`).
- A parameter without a default is optional: left out, it is empty, and an option whose value it is
  disappears, so `\ix[see=#see]` above has no `see` option when `\term` is called without one.
- A macro is called like any command: its parameters are its options, and a misspelt one is an error that
  lists them. A macro that does not use `#body` takes no body.
- A parameter used twice puts its value in twice. A footnote, caption, comment or label in the value is then
  made twice, and redocx warns at the call.
- A macro whose definition is one paragraph works inside text; anything else stands alone as blocks.
- Macros can call macros. They cannot redefine built-in commands. Expansion stops with an error past 32 nested
  calls or 1,000,000 nodes, so a macro that calls itself, or keeps doubling, cannot run forever.
- An error inside a macro's definition points into the definition, with a note for each call it came through.

Parameters also fill in file names, addresses, labels and citation keys, which are written as plain text:

```rdx
\define{see}[target]{see \pageref{#target}}

= Methods {#sec:methods}

The details are on page \see[target=sec:methods].
```

`\#` is a literal `#` there: `\url{https://example.com/\#top}`.

The argument of the call is read as markup, like any text, before it reaches the string body: a pair of `*` or
`_` becomes formatting, and a backtick starts code. A value with formatting in it is an error, "must be plain
text". Escape such characters in the call: `\includegraphics{fig\_\*v2\*.png}`, where `\image{fig_*v2*.png}`
needs no escapes.

## Where definitions go

Definitions are read before the rest of the document, so a macro can be used above its definition. Put them at the
top level of the document, of a file you `\use`, or of a file you `\include` at the top level; not inside another
command. Each name is defined once: a second definition is an error that says where the first one is. A definition
in your document replaces a standard library macro of the same name.

## Files

```text
\include{chapters/02-design.rdx}    the content of another file, here
\use{macros/house.rdx}             the definitions of a macro file (its content is ignored)
\use{std:callout}                  a module of the standard library (only needed with --no-std)
```

A file is loaded once, however often it is used. Paths are relative to the file that names them.

## The standard library

The library holds conveniences Word has no concept of, built only from Word's own parts so that the result stays
editable. The modules are ordinary `.rdx` files in `src/redocx/std/`: read them, or copy one and change it.

Every module is loaded by default, so its macros work without `\use`. A macro of the same name in your document
replaces the library's. To leave the library out, pass `--no-std` to `redocx build` or `redocx check`; `--no-latex`
leaves out only `std:latex`. `\use{std:callout}` then loads that one module.

### `std:callout`

Highlighted boxes: a borderless one-cell table with a shaded background and a bold title.

```rdx
\note{Plain information.}
\tip[title="Shortcut"]{Press F9 to update all fields.}
\warning{Refunds older than 180 days are rejected.}
\caution{Mind the gap.}
\callout[title="Custom", shade=#EDE7F6]{Any colour.}
```

| Macro | Options |
|-------|---------|
| `\callout` | `title` ("Note"), `shade` (#E8F0FA) |
| `\note`, `\tip`, `\warning`, `\caution` | `title` (the macro's name) |

### `std:signature`

Signature blocks for approvals and contracts: underlined tabs in a borderless table, the way they are built by hand
in Word.

```rdx
\signature-block[party="the Customer", name="Jane Doe", role="Director"]

\approval[role="Approved by"]
```

| Macro | Options |
|-------|---------|
| `\signature-block` | `party`, `name`, `role` |
| `\approval` | `role` ("Approved by") |

### `std:latex`

Common LaTeX commands, each defined as its redocx form, so text typed from LaTeX habit works.

```rdx
\chapter{Results}

The rate is \textbf{high} and H\textsubscript{2}O is \texttt{water}.

\newpage
```

It covers `\textbf`, `\textit`, `\underline`, `\texttt`, `\textsc`, `\textsuperscript`, `\textsubscript`,
`\newline`, `\today`, `\ldots`, `\dots`, `\chapter`, `\subsection`, `\subsubsection`, `\newpage`, `\clearpage`,
`\tableofcontents`, `\listoffigures`, `\listoftables`, `\thepage`, `\eqref`, `\autoref`, `\cref`, `\Cref`, `\citep`,
`\parencite`, `\citet` and `\includegraphics`. Other LaTeX commands are errors that say what to write instead; see
[redocx for TeX users](tex.md).

## How far macros go

| You can | You cannot |
|---------|------------|
| name a snippet and reuse it | branch on a value (`if`) |
| pass text, markup and option values | loop, count or compute |
| pass file names, labels and keys (`\image{#file}`) | fill in a field code or a formula (`\field{…}`, `\m{…}`) |
| give parameters defaults, leave them out | change the syntax or catcodes |
| call macros from macros, forward `#body` | redefine built-in commands |
| use a constant in a text option (`title={Contents of \product}`) | define a macro inside another command |
| keep a house library in a file | define the same name twice |

When you need more, [generate the source](generating.md). Because every short form has a command form and options are named, a
generated `.rdx` file is easy to write and to read back.
