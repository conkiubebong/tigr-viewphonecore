# Testing

## Count checks with `vp_testkit`

`VpT(name)` counts checks. `finish` prints the summary and stops the process with a failed assertion when a check failed.

```tigr
from vp_testkit import VpT

def main() -> None:
    t = VpT("example")
    t.eq_int("sum", 1 + 1, 2)
    t.eq_hex("bytes", [10, 255], "0aff")
    t.finish()    # example: passed=2 failed=0

main()
```

## Run the module test

The test is `tests/test_control.tg` in the repository; it is not part of the release ZIP. It covers `vp_control` and `vp_bytes`; the other modules have no test in this repository. From a checkout, with `tigr-bytesutil` cloned next to it:

```sh
daomai run --path . --path ../tigr-bytesutil tests/test_control.tg
```

It prints `test_control: passed=102 failed=0`.

## API

### `vp_testkit`

Compare values and byte sequences in tests. `VpT` tracks successful and failed checks.

- `VpT` — Count successful and failed fixture checks.
- `VpT.ok(check: str, cond: bool) -> None` — Record one boolean check.
- `VpT.eq_int(check: str, got: int, want: int) -> None` — Record got == want for integers.
- `VpT.eq_bool(check: str, got: bool, want: bool) -> None` — Record got == want for booleans.
- `VpT.eq_str(check: str, got: str, want: str) -> None` — Record got == want for strings.
- `VpT.eq_hex(check: str, got: list[int], want_hex: str) -> None` — Record that the byte buffer `got` equals the lowercase hex text.
- `VpT.near(check: str, got: float, want: float, tol: float) -> None` — Record |got - want| <= tol for floats.
- `VpT.skip(what: str) -> None` — Print a visible SKIP line (not counted as pass or fail).
- `VpT.finish() -> None` — Print the summary line and fail the process when a check failed.
