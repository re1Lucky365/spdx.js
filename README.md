path.is
import hashlib
import json
from pathlib import Path
from typing import Any


def _canonical_sha256(payload: bytes) -> str:
    return hashlib.sha256(payload).hexdigest()


def export_quarantine_bundle(
    vault_dir: Path,
    output_dir: Path,
    verify_chain_fn,
) -> dict[str, Any]:
    """Export verified QUARANTINE_RECORD entries into a read-only bundle."""
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file() or not sidecar_path.is_file():
        raise FileNotFoundError("Missing LEDGER.jsonl or LEDGER.sha256 in vault")

    # Fail closed if INV-01..INV-06 or hash-chain verification fails
    verify_chain_fn(vault_dir)

    records: list[dict[str, Any]] = []
    with ledger_path.open("r", encoding="utf-8") as handle:
        for line_no, raw_line in enumerate(handle, start=1):
            line = raw_line.strip()
            if not line:
                continue
            entry = json.loads(line)
            if entry.get("record_type") == "QUARANTINE_RECORD":
                entry["_source_line"] = line_no
                records.append(entry)

    output_dir.mkdir(parents=True, exist_ok=False)

    records_bytes = (
        "\n".join(json.dumps(r, sort_keys=True, separators=(",", ":")) for r in records)
        + ("\n" if records else "")
    ).encode("utf-8")

    sidecar_snapshot = sidecar_path.read_bytes()
    summary = {
        "vault_dir": str(vault_dir),
        "record_type": "QUARANTINE_RECORD",
        "exported_count": len(records),
        "vault_sidecar_sha256": _canonical_sha256(sidecar_snapshot),
    }
    summary_bytes = (json.dumps(summary, indent=2, sort_keys=True) + "\n").encode("utf-8")

    artifacts = {
        "quarantine_records.jsonl": records_bytes,
        "summary.json": summary_bytes,
        "chain_sidecar.snapshot.json": sidecar_snapshot,
    }

    manifest_lines: list[str] = []
    for filename, content in artifacts.items():
        target = output_dir / filename
        target.write_bytes(content)
        digest = _canonical_sha256(content)
        manifest_lines.append(f"{digest}  {filename}")
        target.chmod(0o440)

    manifest_path = output_dir / "MANIFEST.sha256"
    manifest_bytes = ("\n".join(manifest_lines) + "\n").encode("utf-8")
    manifest_path.write_bytes(manifest_bytes)
    manifest_path.chmod(0o440)
    output_dir.chmod(0o550)

    return summary
import hashlib
import json
import os
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, entries: list[dict]) -> tuple[Path, Path]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    lines = [
        json.dumps(entry, sort_keys=True, separators=(",", ":")) + "\n"
        for entry in entries
    ]
    raw_ledger = "".join(lines).encode("utf-8")
    ledger_path.write_bytes(raw_ledger)

    sidecar_payload = {
        "ledger": "LEDGER.jsonl",
        "entry_count": len(entries),
        "ledger_sha256": _sha256_bytes(raw_ledger),
    }
    sidecar_path.write_bytes(
        (json.dumps(sidecar_payload, sort_keys=True) + "\n").encode("utf-8")
    )
    return ledger_path, sidecar_path


def _strict_chain_verifier(vault_dir: Path) -> None:
    """Test verifier enforcing LEDGER.sha256 and unbroken seq/parent_sha256 chain."""
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    raw_ledger = ledger_path.read_bytes()
    sidecar = json.loads(sidecar_path.read_text(encoding="utf-8"))

    if sidecar["ledger_sha256"] != _sha256_bytes(raw_ledger):
        raise ValueError("INV-05/06 failure: LEDGER.sha256 mismatch")

    prev_hash = "0" * 64
    expected_seq = 1
    for raw_line in raw_ledger.splitlines():
        entry = json.loads(raw_line.decode("utf-8"))
        if entry["seq"] != expected_seq:
            raise ValueError(f"INV-02 failure: bad seq {entry['seq']}")
        if entry["parent_sha256"] != prev_hash:
            raise ValueError(f"INV-03 failure: broken parent_sha256 at seq {expected_seq}")
        prev_hash = entry["entry_sha256"]
        expected_seq += 1


def _sample_entries() -> list[dict]:
    e1_body = {"seq": 1, "record_type": "INGEST_SEAL", "parent_sha256": "0" * 64}
    e1_hash = _sha256_bytes(json.dumps(e1_body, sort_keys=True).encode("utf-8"))
    e1 = {**e1_body, "entry_sha256": e1_hash}

    e2_body = {
        "seq": 2,
        "record_type": "QUARANTINE_RECORD",
        "parent_sha256": e1_hash,
        "incident_id": "inc-2026-12-20-001",
    }
    e2_hash = _sha256_bytes(json.dumps(e2_body, sort_keys=True).encode("utf-8"))
    e2 = {**e2_body, "entry_sha256": e2_hash}
    return [e1, e2]


def test_export_quarantine_bundle_verifies_manifest_and_0440_modes(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    out_dir = tmp_path / "exports" / "bundle-001"
    entries = _sample_entries()
    ledger_path, sidecar_path = _seed_vault(vault_dir, entries)
    before_ledger = ledger_path.read_bytes()
    before_sidecar = sidecar_path.read_bytes()

    summary = export_quarantine_bundle(vault_dir, out_dir, _strict_chain_verifier)

    assert summary["exported_count"] == 1
    assert summary["record_type"] == "QUARANTINE_RECORD"

    # Vault must remain unmutated by read-only export
    assert ledger_path.read_bytes() == before_ledger
    assert sidecar_path.read_bytes() == before_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = out_dir / name
        assert path.is_file()
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} expected 0o440, got {oct(mode)}"

    # Verify MANIFEST.sha256 digests match exported artifacts
    manifest_lines = (out_dir / "MANIFEST.sha256").read_text(encoding="utf-8").splitlines()
    assert len(manifest_lines) == 3
    for line in manifest_lines:
        digest, filename = line.split("  ", maxsplit=1)
        assert _sha256_bytes((out_dir / filename).read_bytes()) == digest

    exported_records = [
        json.loads(line)
        for line in (out_dir / "quarantine_records.jsonl")
        .read_text(encoding="utf-8")
        .splitlines()
    ]
    assert len(exported_records) == 1
    assert exported_records[0]["_source_line"] == 2
    assert exported_records[0]["incident_id"] == "inc-2026-12-20-001"


def test_export_empty_quarantine_ledger_still_writes_manifest_and_0440(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    out_dir = tmp_path / "exports" / "bundle-empty"
    entries = [
        {
            "seq": 1,
            "record_type": "INGEST_SEAL",
            "parent_sha256": "0" * 64,
            "entry_sha256": "a" * 64,
        }
    ]
    _seed_vault(vault_dir, entries)

    summary = export_quarantine_bundle(vault_dir, out_dir, _strict_chain_verifier)

    assert summary["exported_count"] == 0
    assert (out_dir / "quarantine_records.jsonl").read_bytes() == b""
    assert (out_dir / "MANIFEST.sha256").is_file()

    for name in (
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ):
        mode = stat.S_IMODE((out_dir / name).stat().st_mode)
        assert mode == 0o440


@pytest.mark.parametrize("mutation_mode", ["ledger_tamper", "sidecar_mismatch", "broken_chain"])
def test_export_fails_closed_on_tampered_vault(tmp_path: Path, mutation_mode: str):
    vault_dir = tmp_path / "vault"
    out_dir = tmp_path / "exports" / f"bundle-{mutation_mode}"
    entries = _sample_entries()
    ledger_path, sidecar_path = _seed_vault(vault_dir, entries)

    if mutation_mode == "ledger_tamper":
        tampered = ledger_path.read_text(encoding="utf-8").replace(
            "inc-2026-12-20-001", "inc-tampered"
        )
        ledger_path.write_text(tampered, encoding="utf-8")
    elif mutation_mode == "sidecar_mismatch":
        sidecar_path.write_text(
            json.dumps({"ledger": "LEDGER.jsonl", "entry_count": 2, "ledger_sha256": "f" * 64})
            + "\n",
            encoding="utf-8",
        )
    elif mutation_mode == "broken_chain":
        bad_entries = [
            entries[0],
            {**entries[1], "parent_sha256": "0" * 64},
        ]
        _seed_vault(vault_dir, bad_entries)

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, out_dir, _strict_chain_verifier)

    # Failed export must not leave a partial bundle directory
    assert not out_dir.exists()


@pytest.mark.skipif(os.name != "posix", reason="POSIX mode bits only")
def test_export_rejects_existing_output_dir(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    out_dir = tmp_path / "exports" / "bundle-exists"
    _seed_vault(vault_dir, _sample_entries())
    out_dir.mkdir(parents=True)

    with pytest.raises(FileExistsError):
        export_quarantine_bundle(vault_dir, out_dir, _strict_chain_verifier)
LEDGER.jsonl
  quarantine-bundle-tests:
    name: Quarantine Bundle Export Tests (Offline)
    runs-on: ubuntu-latest
    needs:
      - preflight-tools
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Verify offline pytest availability
        env:
          PIP_NO_INDEX: "1"
        run: |
          python -m pytest --version

      - name: Run quarantine bundle export tests offline
        env:
          PYTHONPATH: "."
          PYTHONDONTWRITEBYTECODE: "1"
          PIP_NO_INDEX: "1"
          NO_NETWORK: "1"
        run: |
          umask 0027
          python -m pytest -v --basetemp="${RUNNER_TEMP}/pytest-quarantine" tests/test_quarantine_bundle_export.py

# Use Other Packages

**Development on spdx.js has moved to separate, smaller packages.**

[spdx-expression-parse][parse] and [spdx-satisfies][satisfies] are
direct successors to spdx.js.

You may also be interested in [spdx-compare][compare],
[spdx-correct][correct], and [other packages on the npm public
registry][search]. [kemitchell][kemitchell] writes a lot of them.

[compare]: https://www.npmjs.com/package/spdx-compare
[correct]: https://www.npmjs.com/package/spdx-correct
[kemitchell]: https://www.npmjs.com/~kemitchell
[parse]: https://www.npmjs.com/package/spdx-expression-parse
[satisfies]: https://www.npmjs.com/package/spdx-satisfies
[search]: https://www.npmjs.com/search?q=spdx

---

```javascript
var spdx = require('spdx')
```

# Simple License Expressions

```javascript
var assert = require('assert')
assert(spdx.valid('Invalid-Identifier') === null)
assert(spdx.valid('GPL-2.0'))
assert(spdx.valid('GPL-2.0+'))
assert(spdx.valid('LicenseRef-23'))
assert(spdx.valid('LicenseRef-MIT-Style-1'))
assert(spdx.valid('DocumentRef-spdx-tool-1.2:LicenseRef-MIT-Style-2'))
```

# Composite License Expressions

## Disjunctive `OR` Operator
```javascript
assert(spdx.valid('(LGPL-2.1 OR MIT)'))
assert(spdx.valid('(LGPL-2.1 OR MIT OR BSD-3-Clause)'))
```

## Conjunctive `AND` Operator
```javascript
assert(spdx.valid('(LGPL-2.1 AND MIT)'))
assert(spdx.valid('(LGPL-2.1 AND MIT AND BSD-2-Clause)'))
```

## Exception `WITH` Operator

```javascript
assert(spdx.valid('(GPL-2.0+ WITH Bison-exception-2.2)'))
```

## Order of Precedence and Parentheses

```javascript
assert.deepEqual(
  spdx.parse('(LGPL-2.1 OR BSD-3-Clause AND MIT)'),
  { left: { license: 'LGPL-2.1' },
    conjunction: 'or',
    right: {
      left: { license: 'BSD-3-Clause' },
      conjunction: 'and',
      right: { license: 'MIT' } } })

assert.deepEqual(
  spdx.parse('(MIT AND (LGPL-2.1+ AND BSD-3-Clause))'),
  { left: { license: 'MIT' },
    conjunction: 'and',
    right: {
      left: {
        license: 'LGPL-2.1',
        plus: true },
      conjunction: 'and',
      right: { license: 'BSD-3-Clause' } } })
```

# Strict Whitespace Rules

```javascript
assert(!spdx.valid('MIT '))
assert(!spdx.valid(' MIT'))
assert(!spdx.valid('MIT  AND  BSD-3-Clause'))
```

# Identifier Lists

```javascript
assert(Array.isArray(spdx.licenses))
assert(spdx.licenses.indexOf('ISC') > -1)
assert(spdx.licenses.indexOf('Apache-1.7') < 0)
assert(spdx.licenses.every(function(element) {
  return typeof element === 'string' }))

assert(Array.isArray(spdx.exceptions))
assert(spdx.exceptions.indexOf('GCC-exception-3.1') > -1)
assert(spdx.exceptions.every(function(element) {
  return typeof element === 'string' }))
```

# The Specification

```javascript
assert.equal(spdx.specificationVersion, '2.0')
```

[The Software Package Data Exchange (SPDX) specification](http://spdx.org) is the work of the [Linux Foundation](http://www.linuxfoundation.org) and its contributors, and is licensed under the terms of [the Creative Commons Attribution License 3.0 Unported (SPDX: "CC-BY-3.0")](http://spdx.org/licenses/CC-BY-3.0). "SPDX" is a United States federally registered trademark of the Linux Foundation.
