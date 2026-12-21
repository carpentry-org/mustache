# mustache

A [Mustache](https://mustache.github.io) templating library for Carp.

Supports the full spec: variables, HTML-escaped and unescaped output,
sections, inverted sections, object and list contexts, dotted names,
lambdas, partials, inheritance, comments, and set-delimiter tags.

## Installing

```clojure
(load "git@github.com:carpentry-org/mustache@0.4.1")
```

## Usage

`Mustache.template` takes a template string and a `(Map String Mustache)`
context. The `Mustache` sumtype has four value kinds:

- `Str` — a plain string. Empty strings are falsy for section purposes.
- `Lst` — an `(Array (Box Mustache))`. Empty arrays are falsy; non-empty
  arrays cause their enclosing section to iterate once per item.
- `Mp` — a `(Map String (Box Mustache))`. Used as a section value it
  pushes its entries onto the context for the section body; outer
  bindings still fall through.
- `Lambda` — a `(Fn [String] String)` applied to the raw section body, or
  to the empty string in an interpolation tag; its result is re-parsed and
  rendered as a template.

`Mustache.template-with-partials` takes the same two arguments plus a map
of partial sources, so a template that pulls in other templates does not
need them on disk. See [Partials from memory](#partials-from-memory).

`Mustache.template-root` takes a `&Mustache` instead of a map, for the
templates whose top-level context is a bare string, list or number. See
[Non-map contexts](#non-map-contexts).

### Variable substitution

```clojure
(Mustache.template
  "this is a super {{ adjective }} library"
  &{@"adjective" (Mustache.Str @"cool")})
; => "this is a super cool library"
```

`{{name}}` HTML-escapes its value. `{{{name}}}` and `{{& name}}` leave it
raw.

### Sections

A section on a truthy `Str` renders its body once, with that string bound
as `{{.}}`. On a falsy value (empty `Str`, empty `Lst`) the whole section
is skipped:

```clojure
(Mustache.template
  "{{#visible}}shown{{/visible}}{{^visible}}hidden{{/visible}}"
  &{@"visible" (Mustache.Str @"")})
; => "hidden"
```

### Lists

A section on an `Lst` iterates. Every item is bound as `{{.}}` for its own
pass over the body; items that are `Mp` also push their fields onto the
context:

```clojure
(Mustache.template
  "<ul>{{#users}}<li>{{name}}</li>{{/users}}</ul>"
  &{@"users" (Mustache.Lst
              [(Box.init (Mustache.Mp {@"name" (Box.init (Mustache.Str @"Ada"))}))
               (Box.init (Mustache.Mp {@"name" (Box.init (Mustache.Str @"Grace"))}))])})
; => "<ul><li>Ada</li><li>Grace</li></ul>"
```

### Object contexts

A section on an `Mp` renders its body once with the map on top of the
context stack. Outer keys fall through:

```clojure
(Mustache.template
  "{{#user}}{{name}} ({{role}}){{/user}}"
  &{@"user" (Mustache.Mp {@"name" (Box.init (Mustache.Str @"Ada"))})
    @"role" (Mustache.Str @"admin")})
; => "Ada (admin)"
```

### The implicit iterator

`{{.}}` is whatever value the innermost enclosing section pushed: a list
item, a truthy `Str`, or an `Mp`. An `Mp` renders as the empty string, but
it still shadows an implicit iterator bound further out. A lambda section
renders against the enclosing context, so it leaves `{{.}}` alone.

```clojure
(Mustache.template
  "{{#greeting}}{{.}}, {{name}}!{{/greeting}}"
  &{@"greeting" (Mustache.Str @"Hello") @"name" (Mustache.Str @"Ada")})
; => "Hello, Ada!"
```

### Non-map contexts

The Mustache data model allows any value as the top-level context, not only
an object. `Mustache.template-root` takes an `&Mustache` root and binds it as
`{{.}}` for the whole template:

```clojure
(Mustache.template-root "Hello, {{.}}!" &(Mustache.Str @"world"))
; => "Hello, world!"
```

A `Lst` root iterates at the root level:

```clojure
(Mustache.template-root
  "{{#.}}({{value}}){{/.}}"
  &(Mustache.Lst
    [(Box.init (Mustache.Mp {@"value" (Box.init (Mustache.Str @"a"))}))
     (Box.init (Mustache.Mp {@"value" (Box.init (Mustache.Str @"b"))}))]))
; => "(a)(b)"
```

An `Mp` root also contributes its entries to plain name lookup, so it renders
the same as the equivalent map handed to `Mustache.template`. Against a `Str`
root a `{{name}}` tag has nothing to resolve against, so it renders empty and
its section is skipped.

`Mustache.template` leaves the top-level `{{.}}` unbound, which is the one way
the two differ on a map. `Mustache.template-root-with-partials` is the
partials-map variant.

### Dotted names

A dotted name walks nested `Mp` values. The first segment is looked up on
the context stack; each further segment must be a key of the previous
segment's map:

```clojure
(Mustache.template
  "{{user.address.city}}"
  &{@"user" (Mustache.Mp
             {@"address" (Box.init
                          (Mustache.Mp {@"city" (Box.init (Mustache.Str @"Berlin"))}))})})
; => "Berlin"
```

Dotted names work in interpolation, sections (`{{#a.b}}…{{/a.b}}`), and
inverted sections. If any segment is missing or is not a map, the name is
treated as absent — interpolation renders empty, a section is skipped, and
an inverted section renders. A bare `{{.}}` remains the implicit iterator.

### Lambdas

A lambda receives the raw (unrendered) section body as input. Its return
value is parsed as a Mustache template and rendered against the current
context, so any tags in the body — or tags the lambda emits — are
interpolated:

```clojure
(Mustache.template
  "{{# shout }}hello{{/ shout }}"
  &{@"shout" (Mustache.Lambda (fn [s] (String.append &s "!!")))})
; => "hello!!"

(Mustache.template
  "{{# wrap }}{{ name }}{{/ wrap }}"
  &{@"wrap" (Mustache.Lambda (fn [s] (String.append &s "!")))
    @"name" (Mustache.Str @"world")})
; => "world!"
```

The output is re-parsed with the delimiters in effect at the section tag,
per the Mustache spec.

A lambda used in an interpolation tag is called with the empty string, since
the spec gives interpolation lambdas no argument:

```clojure
(Mustache.template
  "Hello, {{ lambda }}!"
  &{@"lambda" (Mustache.Lambda (fn [_] @"{{ planet }}"))
    @"planet" (Mustache.Str @"world")})
; => "Hello, world!"
```

Here the output is re-parsed with the default delimiters, not the ones in
effect at the tag, and the lambda is called again for every occurrence. What
it renders to is escaped for `{{ lambda }}` and left alone for
`{{{ lambda }}}`.

A lambda that changes the context, for example a global map passed to
`Mustache.template`, does not affect the render in progress: a context that
holds a lambda is copied once before rendering.

### Partials

`{{> name}}` loads `name.mustache` from disk and renders it with the
current context. Missing files render as empty.

A partial that stands alone on its line has that line removed, and every
non-empty line of the partial's source is indented to the column the tag
stood at before it is parsed:

```clojure
; item.mustache is "<li>{{name}}</li>\n"
(Mustache.template
  "<ul>
  {{> item}}
</ul>
"
  &{@"name" (Mustache.Str @"Ada")})
; => "<ul>\n  <li>Ada</li>\n</ul>\n"
```

Because the indent is applied to the partial's source rather than to its
rendered output, newlines inside an interpolated value are not indented.
Nested partials accumulate indentation.

### Partials from memory

`Mustache.template-with-partials` takes a third argument, a
`(Map String String)` from partial name to partial source, and resolves
`{{> name}}` and `{{<name}}` from it before touching the filesystem:

```clojure
(Mustache.template-with-partials
  "<ul>{{> item}}</ul>"
  &{@"name" (Mustache.Str @"Ada")}
  &{@"item" @"<li>{{name}}</li>"})
; => "<ul><li>Ada</li></ul>"
```

A name that is not a key of the map is read from `name.mustache` as before,
and a name that is in neither renders as the empty string. Map-sourced
partials are indented, parsed and budgeted exactly like file-sourced ones,
so a partial that names itself still terminates.

`Mustache.template` is `template-with-partials` with an empty map, so it
keeps reading every partial from disk.

### Inheritance

`{{$name}}default{{/name}}` is a block: a named spot in a template that
can be filled in from elsewhere. On its own it renders its default body.

`{{<name}}…{{/name}}` is a parent: it injects `name.mustache` (or the map
entry `name`, under `template-with-partials`) just like a partial, except
that the blocks written directly inside it replace the
same-named blocks of the injected template. Any other content inside a
parent tag is ignored.

```clojure
; page.mustache is "<h1>{{$title}}Untitled{{/title}}</h1>\n"
(Mustache.template
  "{{<page}}{{$title}}Hello{{/title}}{{/page}}"
  &{})
; => "<h1>Hello</h1>\n"
```

Block names live in their own namespace: they are never looked up in the
context, and a context entry of the same name does not override a block.

Overrides stay in scope for partials and further parent tags encountered
while rendering, so a layout can be refined in several steps. When the
same name is overridden at more than one level, the outermost override
wins:

```clojure
; base.mustache   is "{{$a}}base{{/a}}"
; middle.mustache is "{{<base}}{{$a}}middle{{/a}}{{/base}}"
(Mustache.template "{{<middle}}{{$a}}top{{/a}}{{/middle}}" &{})
; => "top"
```

A parent or block whose opening and closing tags sit on a line of their
own — they need not be on separate lines — has that line removed, and its
content is reindented to the column the tag stood at.

### Set delimiters

`{{=< >=}}` changes the open/close delimiters for the rest of the
template (or section body):

```clojure
(Mustache.template
  "{{=& &=}}hello, &name&"
  &{@"name" (Mustache.Str @"world")})
; => "hello, world"
```

## Notes

- Names inside tags are trimmed: `{{ thing }}` looks up `"thing"`.
- Opening and closing section markers must use consistent names —
  `{{/thing}}` does not close `{{^ thing }}`.
- Templates are processed at byte level, which is correct for ASCII and
  UTF-8 input as long as the delimiters themselves are ASCII.
- Rendering nests at most 128 levels deep, and one render emits at most
  1048576 bytes; each expansion costs a further 16 bytes of that same
  budget, so at most 65536 subtrees are expanded even when they emit
  nothing. Past any of these the offending subtree renders as the empty
  string, like a partial naming a missing file. The depth limit stops a
  partial, parent or lambda that pulls itself back in once; the byte budget
  stops one that pulls itself back in twice and fans out exponentially, and
  because it counts bytes rather than expansions it does so whatever the
  size of the body being repeated. The budget is shared by the whole
  render, so a template that legitimately emits more than 1048576 bytes —
  iterating over a very large list, say — is truncated too. Recursion that
  terminates on the data running out, as in the spec's recursive-partial
  case, is unaffected.

<hr/>

Have fun!
