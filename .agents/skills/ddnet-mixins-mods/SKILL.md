---
name: ddnet-mixins-mods
description: Create, integrate, validate and build standalone DDNet/client-fork mods with ddmix manifests, C++ overlays, structural edits, injections and components.
---

# ddnet-mixins mod authoring

## Working model and package layout
- Work in this repository; keep upstream checkouts unchanged. A mod is a package, not a patched DDNet checkout or runtime DLL.
- Layout: `mods/<package>/mixin.toml`, optional `hooks/**` snippets, optional `src/game/client/**` mod-owned C++ headers/sources, and appropriate licenses.
- `--mods` names the PARENT containing immediate package directories, not the package itself. All enabled packages there participate; use a dedicated parent to test a mod alone.
- Discovery only supports overlay sources beneath `src/game/client/**`, mapped to `game-client`; CMake integration is automatic. Use unique paths/names, not copies of host components; inspect the plan for mapping/collision errors.
- `hooks/` is NOT auto-compiled. Put fragments there; put full compilation units/classes in `src/`. Includes of mod headers normally use `<game/client/...>` without `src/`.
- First read the intended host definitions and registration/config/menu structures. Fork APIs differ; parser coverage is not proof that a selector or C++ snippet is valid.

## Minimal mixin.toml (a complete hook-only package)
```toml
[mod]
id = "my-mod"
name = "My Mod"
version = "0.1.0"
enabled = true

[compatibility]
ddnet = "*"
# Optional dependencies table: dependency MOD IDs mapped to "*", e.g. [dependencies] then shared-mod = "*".
[[injections]]
id = "init-head"
file = "src/game/client/gameclient.cpp"
target = "CGameClient::OnInit"
kind = "HEAD"
content = "\n\t/* valid C++ statements here */\n"
```
- Required metadata: nonempty name/version and valid id; enabled defaults true. IDs contain only lowercase ASCII letters, digits, hyphens, with no leading/trailing hyphen.
- Compatibility is optional; currently ONLY `"*"` is supported for ddnet and dependency versions (no semver constraints). Dependencies must be enabled/discovered; missing dependencies/cycles fail.
- Root keys: `mod`, `compatibility`, `dependencies`, `edits`, `injections`, singular `component`, plural `components`. Unknown typed fields are errors; do not invent cancellable/build/link/source-list options.
- Every edit/injection requires a valid `id` unique across BOTH lists after client filtering, a normalized host `file = "src/..."`, and optional integer `priority = 0`.
- Paths use `/`, never absolute paths, backslashes, empty segments, `.` or `..`. Snippet/helper paths must be mod-relative regular UTF-8 files beneath `hooks/`; symlink components are rejected.

## Injections: statements in an existing function
- Fields: `id`, `file`, qualified function `target`, `kind`, exactly ONE of `content`, `content_file = "hooks/x.cpp"`, `helper = "hooks/x.cpp"`; optional `parameters`, `priority`, and kind-specific fields below.
- `parameters = "(int *pData)"` matches EXACT trimmed parenthesized source text, including parameter names/spacing; use it to disambiguate overloads, not a guessed normalized signature.
- HEAD inserts after the opening brace; TAIL inserts before the closing brace, NOT before every return. Inline/file snippets can access `this`, parameters and in-scope members; HEAD cannot use locals declared later.
- BEFORE_CALL / AFTER_CALL require `callee = "Client()->SendPackMsgActive"` (or another exact supported chain); select one outermost standalone call statement, not calls buried in expressions/branches/loops/lambdas.
- MODIFY_ARG additionally requires zero-based `argument = 0`; content is the replacement argument expression. Conditional directives/ambiguous template-angle argument boundaries are conservatively rejected for call queries.
- RETURN replaces the expression of exactly one final nonempty return; nested/multiple/control-flow returns or conditional directives fail. Content is an expression, not `return ...;`.
- OVERWRITE replaces body INTERIOR, preserving signature/braces; provide statements without a second outer body. WRAP requires exactly one `{{original}}`, inserts the original as a nested block, and rejects original return/goto/co_return.
- No CANCEL kind, automatic return interception, forwarding or inferred cancellation exists. An inline return affects the host function; ensure its return type and required side effects are respected.
- Snippets are inserted VERBATIM, with no implicit newline/indentation/style conversion. Supply whitespace to avoid merging tokens; includes/definitions belong at file scope, not inside body hooks.

## Generic [[edits]] and selectors
- Required: `id`, `file`, `action`, `target`. INSERT requires `position` plus exactly one `content`/`content_file`; REPLACE requires one payload and NO position; REMOVE has neither payload nor position.
- Positions: BEFORE/AFTER selected span; BODY_START/BODY_END require a body; START/END are file-boundary insertions for `{ kind = "file" }`.
- Function: `target = { kind = "function", name = "CGameClient::OnInit", parameters = "()" }`; BEFORE/AFTER/REPLACE/REMOVE operate on the whole definition, not just statements.
- Comment: `{ kind = "comment", text = "unique nonempty substring" }` selects one lexical comment; useful for repeatedly included macro headers. Class: `{ kind = "class", name = "N::C" }` supports body-boundary insertion only.
- Tokens: `{ kind = "tokens", words = ["class", "CMenus", ":", "public", "CComponent", "{"], block = true }`; words are exact lexical tokens (punctuation separate), ignoring trivia, not raw substring search.
- Optional token `within = "CControls::SnapInput"` restricts matching to that unique function body. `block = true` requires the LAST token to be `{`, `(` or `[` and selects ONLY its balanced delimiter span, not the preceding words; e.g. replacing `[... ]` can resize an array.
- `{ kind = "body", name = "C::Fn", parameters = "()" }` selects body interior; `{ kind = "return_expression", function = "C::Fn" }` and `{ kind = "call", function = "C::Fn", callee = "F", argument = 0 }` expose the corresponding restricted expression/call selectors.
- Specialized selectors: `{ kind = "constructor_body", name = "C::C", parameters = "()" }`, `{ kind = "conditional_body", names = ["qualifiedAlternative"] }`, `{ kind = "macro_body", name = "TEST", arguments = ["Suite", "Case"] }`.
- Constructor/conditional selectors prove a brace body without rewriting opaque headers/initializers; BODY_START/END insert, REPLACE/REMOVE select the brace-delimited body. Conditional names must describe the complete alternative-name set sharing that body.
- Macro arguments match trimmed source text, not expanded C++; macro BEFORE/AFTER/REPLACE/REMOVE select the full invocation/body. Constrained overload: `{ kind = "constrained_function", name = "f", parameters = "(T x)", constraint = "requires Concept<T>" }` uses exact clause text.

## Separate helper mode (optional, not ordinary content_file)
- Only HEAD/TAIL targeting an unconditional out-of-class translation-unit-scope function in a `.cpp`; namespace/extern blocks, templates, inline class definitions and conditional definitions are rejected.
- Use `helper = "hooks/x.cpp"` and `bindings = [{ name = "flags", ty = "int &", value = "m_aInputData[g_Config.m_ClDummy].m_PlayerFlags" }]` instead of content/content_file. Bindings are invalid without helper.
- ddmix generates a same-unit `static void` function before the target and a call inside it. Hook file is only its body; no implicit this/host parameters/private access. Bind explicit values/references/pointers; qualify scoped types.
- Binding names must be unique nonreserved C++ identifiers; types support simple qualified/template/pointer/reference forms. Values are balanced expressions without directives/comments/semicolons/blocks; avoid interdependent side effects.
- Bare `return;` exits ONLY the helper; return values, goto, coroutines, implicit this, preprocessor directives and cancellation are unsupported. Add required includes with a file-scope edit.

## Components, configuration and host UI
- Single registration: `[[component]]` with `class = "CMyMod"`, `header = "game/client/components/my_mod.h"`, `member = "m_MyMod"`, `register_in = ["all", "input"]`, optional `priority = 0`.
- Group registration: `[[components]]` with `register_in = ["all"]` and `members = [{ class = "CMyMod", header = "game/client/components/my_mod.h", member = "m_MyMod" }]`. Groups have NO priority/class/header/singular member fields.
- `all` is mandatory, `input` optional; no other/duplicate categories. Class/member are simple C++ identifiers. Header must exist in the mod source tree and declare direct `public CComponent` inheritance; add header guards and `int Sizeof() const override { return sizeof(*this); }` plus needed callbacks.
- ddmix wires CGameClient includes, value members and lifecycle/input collections automatically; do NOT manually duplicate registration. Components append without reordering host entries; duplicate/existing member names or changed registration layouts fail.
- Group/member array order is retained; groups expand before singles, then component priority/declaration order applies within dependency-ordered mods. Only compilation verifies full lifecycle/API compatibility.
- Config pattern: INSERT a `hooks/config_variables.cpp` fragment at a unique comment in `src/engine/shared/config_variables.h`; declare `MACRO_CONFIG_INT(MyModEnabled, my_mod_enabled, 0, 0, 1, CFGFLAG_CLIENT | CFGFLAG_SAVE, "Enable mod")`, read `g_Config.m_MyModEnabled`.
- Config fragments are intentionally WITHOUT include guards: DDNet expands them repeatedly with different macros. Prefix identifiers/console names; rendered INT/COL/STR config collisions are checked, accounting for exclusive arms of the same #if.
- Settings integration usually needs coordinated enum, label/navigation-array, range-limit and rendering edits; no automatic settings-page adapter exists. Check host/fork-specific counts and indexes, not only successful insertion.

## Client filters, ordering and correctness
- Add `clients = { include = ["BestClient*"], exclude = ["BestClient-legacy"] }` to table-array rules (also group members/bindings). Match the CANONICAL INPUT CHECKOUT FOLDER name, case-sensitively, not remote/version/staging; `*`/`?` match whole names.
- Omitted include means all; empty include means none; exclude wins. No slashes/drive prefixes/control characters in patterns. Filtered entries disappear before typed validation, hook reads, ID checks and target resolution; mutually exclusive variants may reuse IDs.
- Filters require DDNet context, even for `list`; an active group cannot become empty. Rule filtering does NOT disable source-overlay discovery; isolate incompatible source packages or use appropriate C++ guards.
- All selectors resolve against ORIGINAL immutable bytes; a later edit cannot target text generated by an earlier edit. Dependencies precede ascending edit priority then stable ID; same-offset inserts follow that order.
- Missing/ambiguous/unsupported targets fail rather than guessing. Overlapping replacements/removals and insertions strictly inside replaced spans fail; boundary inserts are allowed. Never fix a selector by hardcoding upstream line offsets.

## Verification workflow (replace paths; ddmix executable must be on PATH)
```sh
cargo build --release --locked
ddmix locate --file workspace/ddnet/src/game/client/gameclient.cpp --function CGameClient::OnInit
ddmix list --mods mods --ddnet workspace/ddnet
ddmix plan --ddnet workspace/ddnet --mods mods --diff
ddmix check --ddnet workspace/ddnet --mods mods
ddmix apply --workspace workspace --ddnet workspace/ddnet --mods mods
ddmix build --workspace workspace --ddnet workspace/ddnet --mods mods --build-dir workspace/build-ddmix
```
- Binary: `target/release/ddmix.exe` on Windows, `target/release/ddmix` elsewhere. plan/check validate selectors, conflicts, overlays/config/CMake structure and emit plans without writes; they do NOT compile or execute CMake.
- apply regenerates `workspace/.ddmix/staging/ddnet/` from the untouched host; manually altered generated files cause refusal. Never develop in staging. build applies first, configures CMake and builds `game-client`; keep build output outside `.ddmix`/original checkout.
- DDNet compiler/CMake/dependencies remain required. Optional `--libraries /path/to/ddnet-libs` stages a dependency checkout; extra settings use repeated `--cmake-arg=-DNAME=VALUE`. Test every intended fork and runtime behavior; report structural checks separately from actual compilation/runtime success.
- For details beyond this compact reference: `docs/{edits,advanced-injections,helpers,client-filters,staging,compatibility}.md`, `examples/`, and current manifest/transform schema. Prefer current code/schema over assumptions from older mods.