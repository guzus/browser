# browser

An experimental headless browser for agents, written entirely in plain [Rattle](https://github.com/anthropics/rattle). The first milestone turns a local UTF-8 HTML fragment into a queryable element tree. There is no network access, JavaScript execution, CSS layout or painting yet.

## Try it

After building on x86-64 Linux, run the following from the repository root.

```sh
echo '<nav><a class="item" href="/guide">Read <b>this</b></a></nav>' | ./browser .item
```

```json
[{"index":1,"parent":0,"tag":"a","id":"","class":"item","href":"/guide","text":"Read this"}]
```

Run `./browser < page.html` for the entire tree. Supply one tag, `'#id'` or `.class` to filter it. Quote ID selectors so your shell keeps the hash. Tags ignore ASCII case. ID and class matches are exact and case-sensitive. Selector names accept ASCII letters, digits, hyphens and underscores. Tags must start with a letter.

Indices start at zero in document order and stay stable across queries. A parent can be outside the result. Missing attributes are empty strings. Links retain their original relative paths. Text includes descendants without inserted whitespace, similar to DOM textContent. Each text preview stops at a UTF-8 boundary within 1,024 bytes and reports `"truncated":true` if shortened.

## Build and test

Use [Rattle at 3237c149](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle) on x86-64 Linux. Follow [upstream's bootstrap instructions](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#building-from-source). Set `RT` to the directory containing `build/rattle` in that checkout.

```sh
(cd "$RT" && bazel build --output_groups=code //library/{core,os,access,heap,global,alloc,std})
compiler="$RT/build/rattle"
lib="$RT/bazel-bin/library"
```

For an existing compiler with a flat directory of compiled library files, set `compiler` to the executable and `lib` to the directory containing `std.rti` instead. From the browser checkout in Bash, run

```sh
crates=()
for c in core os access heap global alloc std; do
  path="$lib/$c/$c.rti"
  if [ ! -f "$path" ]; then path="$lib/$c.rti"; fi
  crates+=("$c=$path")
done
"$compiler" build --unproved --crate-name browser --output browser \
  --library-crates core,os,access,heap,global,alloc,std \
  "${crates[@]}" browser=src/main.rt,core,std
./browser --test
```

This build skips proofs. Neither the compiler nor this program should be trusted with hostile input. Use an isolated environment and trusted fixtures. See [upstream limitations](https://github.com/anthropics/rattle#security-considerations).

## Scope and limits

- Input is capped at 1 MiB, 16,384 elements and 128 open elements. Errors go to stderr and return a nonzero exit code. A valid query with no matches prints `[]`.
- The parser handles quoted and unquoted attributes, comments, void tags and text inside title and textarea. Script and style elements are omitted. It decodes `&amp;`, `&lt;`, `&gt;`, `&quot;`, `&#39;` and `&nbsp;` once.
- This is an HTML subset. It does not implement the HTML5 tree builder, automatic end tags, namespaces, visibility rules, URL resolution or compound selectors. An end tag closes through its nearest open match. Unmatched ends are ignored.

## Development

The next milestones are HTML tree construction fixtures, descendant selectors and URL resolution. Add a regression case in [src/tests.rt](src/tests.rt) with each parser change. Keep implementation and tests in the native Rattle dialect.
