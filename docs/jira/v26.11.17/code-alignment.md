# code-alignment — clnrm_prototype v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/clnrm_prototype`
- Branch at generation: master
- HEAD: 973ac2326a6a8dafc69d1d7a3e32e2b24d9b06d7
- Tracked files: 301
- Tracked docs markdown: 104

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 11
- `.github`: 5
- `benches`: 5
- `bin`: 3
- `docs`: 107
- `examples`: 46
- `src`: 63
- `tests`: 61

## Prior doc waves
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/clnrm_prototype
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
