# TailWindowReceipt 1.0

[配布ZIPをダウンロード](./TailWindowReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review head/tail migrations before an off-by-one, sign, final unterminated record or filename header changes the bytes handed to a downstream step.** GNU head -0 means all body, head 0 means no body, GNU tail +0/+1 mean all body, and tail 0/-0 mean no output even with verbose headers in the tested version. This offline tool selects minimum permitted policy edits by actual head/tail output and independently modeled source windows.

日本語（配布ZIP内: `README.ja.md`） · Evidence and validation（配布ZIP内: `VALIDATION.md`） · [MIT](LICENSE)

## Try

Python 3.10+ intended, CPython 3.12.16 verified. Trusted existing head and tail (GNU coreutils) **9.7**, locale executable with LC_ALL=C charmap ANSI_X3.4-1968 required. Strict version/locale pin; other GNU versions/BSD/BusyBox/uutils unsupported and held. No install, network, account, paid API or shell. Only supplied synthetic bytes placed in fixed-name temporary files and stdin; generated temporary files cleaned. No user files inspected/edited.

Extract the archive and run from project directory:
```sh
python3 -B tail_window.py plan examples/01-head-minus-zero-is-all.json --out receipt.json --export replay
python3 -B tail_window.py check examples/01-head-minus-zero-is-all.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir actual-bins > actual.json
cmp actual.json replay/trace.json
cmp actual-bins/Main.bin replay/Main.bin
```
Use new paths. First example input a LF b LF c (last LF absent), head -0 returns full input, head 0 empty. One edit restores full output. Standalone bin is rerun through actual GNU tools, not copied. See walkthrough/; examples/index.json lists the 40 synthetic cases.

## Sign, EOF and headers (observed 9.7)

| count literal | head | tail |
|---|---|---|
| positive N | first N units | last N units |
| -N (N≥1) | omit last N units | last N units |
| +N (N≥1) | first N units | begin at 1-based N, skip N-1 |
| 0 | empty body; headers possible | no output, even verbose |
| -0 | all body | no output, even verbose |
| +0 | empty body; headers possible | all body, same as +1 |

Head +N accepted in this tested version (usual documentation shows [-]NUM), not a portability guarantee. Literal sign must be preserved: integer conversion erases -0/+0 distinctions. Counts exceeding length clip to boundary. Nonempty last unterminated line counts as a line and preserves exact body bytes; no implicit final LF or NUL added. In byte mode multi-byte UTF-8 may split. Filename headers still use LF with -z, and extra LF is inserted before each later header independently of previous body termination. Empty bodies may have headers except tail last-zero early exit.

## Contract

Exactly version, steps, fixtures, views. Example:
```json
{
  "version":1,
  "steps":[{"old":{"tool":"head","unit":"lines","count":"-0","sources":["A"],"headers":"auto","zero":false,"locale":"C"},
    "choices":[{"tool":"head","unit":"lines","count":"0","sources":["A"],"headers":"auto","zero":false,"locale":"C"},
               {"tool":"head","unit":"lines","count":"-0","sources":["A"],"headers":"auto","zero":false,"locale":"C"}]}],
  "fixtures":{"Main":{"streams":{"A":"610a620a63","B":"","C":"","S":"","O":""},"probes":["0a","00","61"]}},
  "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
}
```

Version integer1, steps 1–48 each exactly old/choices, 1–5 distinct choices, index0 initial candidate. Old not automatically permitted. Fixtures 1–6, each exactly streams/probes. Streams exactly A/B/C/S/O, even-length lowercase hex, each max128 bytes and sum≤512 initially, empty allowed. A/B/C fixed, S stdin data, O initially fixture O then previous verified output. Each step reopens named inputs, starts fresh stdin. Probes 0–16 distinct nonempty lowercase hex literals of 1–8 bytes. Fixture/view names ASCII letter then up to 31 ASCII alphanumeric/underscore/hyphen. UTF-8 input JSON max6,000,000 bytes; duplicate/unknown keys, invalid lengths/values, nonfinite values rejected.

### Policy (seven fields)

| Field | Values |
|---|---|
| tool | head, tail |
| unit | lines (-n), bytes (-c) |
| count | literal string unsigned/+/- integer 0–256; canonical decimal digits, no leading zeros except 0, no multiplier suffix |
| sources | ordered 1–6 operands from A,B,C,S,O; repeated named operands allowed, S at most once |
| headers | auto (>1 operands), quiet (-q), verbose (-v) |
| zero | bool true NUL record separator (-z), false LF; no body effect in bytes mode |
| locale | exactly C |

A/B/C/O fixed relative filenames inside new temporary directory. Repeated named inputs each reopen same bytes. S uses "-" and C native header name "standard input"; repeated stdin excluded to avoid read-ahead ambiguity. No custom filename/path, user executable, arbitrary flags, tail follow/retry/pid or shell.

### Trace / views

Stage0 = original O, stage n after step n. Status initial/ok/limit/unsupported_runtime/native_mismatch/blocked; output_hex actual verified stream, size, valid_utf8, lf_count/nul_count (physical bytes), counts of nonoverlapping literal probes, parts, diagnostic (native exit code/stderr), mismatch. Each model part: source, zero-based operand, input_size, unit_count (bytes or logical lines including final nonempty unterminated), unit_span/byte_span zero-based end-exclusive original input bounds; header_hex (including separator LF before later headers), body_hex. Empty head span starts at 0; empty tail starts at input end; these are model conventions. Byte mode spans coincide. No output-position/grapheme index claim. Full concatenated parts checked against actual native stream, single-body witnesses also tested. A following header's LF is distinct from earlier body's terminator. Native bytes and success diagnostic must agree. Any discrepancy/native failure holds. Tested profiles had no actual discrepancy; synthetic fault injection verifies that gate. Stage maximum2,048 produced bytes, checked after single bounded call; oversized output yields limit and subsequent blocked, never truncated success.

1–60 views, unique id, at least one hard. Exactly id,fixture,stage,metric,target (+probe for count). Stage0 initial, n after step n. target old retains old observation, candidate keeps initial candidate, soft affects secondary score. Metrics state (full stage), output_hex, size, valid_utf8, lf_count, nul_count, counts, parts, diagnostic, status, count (declared probe). Exact equality including list order. output_hex preserves byte stream, parts preserves source/window evidence. Size/valid_utf8 alone do not preserve data.

## Search and output

Old and current candidate replay first. Any evaluated model/native discrepancy or failed runtime/native call → hold_native even if another vector at that depth seems feasible. If reference exceeds limit hold_reference_limit, other oversized vectors excluded. Increase edited-step count, finish entire first feasible depth, rank by # edited sites, # declared observations changed from initial candidate (hard/soft), lexicographic whole choice-index vector. --cap1–10,000 evaluated candidate vectors, initial candidate counts, old doesn't. Interrupted depth hold_cap; exhausted hold_infeasible. Nominal choices not materialized. Four-second timeout per native invocation; total search time not guaranteed.

Exit0 match/repair, 3 hold, 2 invalid/I/O/oversize/check mismatch. Receipt contains canonical contract hash, runtime, reference traces, targets, count and selected evidence on success. check regenerates entire receipt at stored cap and runtime; valid holds verify. Not a digital signature. Success export writes replay.py, recipe.json, trace.json, observations.json plus raw <fixture>.bin. Standalone replay --out-dir writes bins only on complete safe execution. No overwrite. Receipts contain all supplied input/body bytes; avoid sensitive data.

## Scope

Fixed GNU9.7/C, bounded finite snapshots, no arbitrary path/raw shell/multiple stdin operands, follow/rotation, count suffix, text segmentation, universal correctness across inputs or versions, performance/novelty/demand claim. Actual and independent validator details in VALIDATION.md.

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```
