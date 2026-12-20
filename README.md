Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Add All missing master scripts and all master Jason scripts and keys badges and permissions and license fully legal and protected globally 
#!/usr/bin/env bash
# SPDX-License-Identifier: MIT OR Apache-2.0
set -euo pipefail

: "${ALLOWED_OWNERS:=re1Lucky365,adpsnake7-beep,adpbetty}"
: "${SCAN_ROOT:=${PWD}}"
: "${OUT_JSON:=artifacts/github_assets_inventory.json}"

mkdir -p "$(dirname "${OUT_JSON}")"

python3 - "${SCAN_ROOT}" "${ALLOWED_OWNERS}" "${OUT_JSON}" <<'PY'
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import subprocess
import sys

scan_root = Path(sys.argv[1]).resolve()
allowed_owners = [o.strip() for o in sys.argv[2].split(",") if o.strip()]
out_json = Path(sys.argv[3]).resolve()

repos: list[dict[str, object]] = []
for root, dirs, _files in os.walk(scan_root):
    root_path = Path(root)
    if (root_path / ".git").exists():
        dirs[:] = []
        remotes: dict[str, str] = {}
        try:
            proc = subprocess.run(
                ["git", "remote", "-v"],
                cwd=root_path,
                check=True,
                text=True,
                capture_output=True,
            )
            for line in proc.stdout.splitlines():
                parts = line.split()
                if len(parts) >= 2:
                    remotes[parts[0]] = parts[1]
        except subprocess.CalledProcessError:
            pass

        matched_owners = [
            owner for owner in allowed_owners
            if any(owner in url for url in remotes.values())
        ]
        head_sha = None
        try:
            head_sha = subprocess.run(
                ["git", "rev-parse", "HEAD"],
                cwd=root_path,
                chchmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $BUNDLE_NAME"
git bundle verify "$BUNDLE_FILE"

info "VERIFIED OK: $BUNDLE_DIR (mode=${MODE}, sha256=${ACTUAL_BUNDLE_SHA:0:12}...)"
chmod 0750 scripts/verify_bundle.sh

# GPG-signed bundle export
./scripts/verify_bundle.sh ./bundle-exports/adpbetty-one-way-vault-20261220T190000Z

# SSHSIG-signed bundle export with optional revocation list (KRL)
SSH_ALLOWED_SIGNERS=~/.ssh/allowed_signers \
SSH_REVOCATION_LIST=~/.ssh/revoked_keys \
./scripts/verify_bundle.sh ./bundle-exports/adpbetty-one-way-vault-20261220T190000Z
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        "sig=\"\"\n"
        "data=\"\"\n"
        "while [[ $# -gt 0 ]]; do\n"
        "  case \"$1\" in\n"
        "    --verify) shift; sig=\"${1:-}\"; data=\"${2:-}\"; break ;;\n"
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        "[[ -n \"$sig\" && -f \"$sig\" ]] || exit 1\n"
        "[[ -n \"$data\" && -f \"$data\" ]] || exit 1\n"
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    source_repo.mkdir()

    subprocess.run(["git", "init", "-b", "main"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    (source_repo / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _run_verify(bundle_dir: Path, fake_bin: Path) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    # Re-seal MANIFEST.sha256 so the test isolates provenance mismatch rather than manifest drift
    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        "sig=\"\"\n"
        "data=\"\"\n"
        "while [[ $# -gt 0 ]]; do\n"
        "  case \"$1\" in\n"
        "    --verify) shift; sig=\"${1:-}\"; data=\"${2:-}\"; break ;;\n"
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        "[[ -n \"$sig\" && -f \"$sig\" ]] || exit 1\n"
        "[[ -n \"$data\" && -f \"$data\" ]] || exit 1\n"
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    source_repo.mkdir()

    subprocess.run(["git", "init", "-b", "main"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    (source_repo / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _run_verify(bundle_dir: Path, fake_bin: Path) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined


@pytest.mark.parametrize(
    "owners",
    [
        ["re1Lucky365", "untrusted-org"],
        ["external-mirror"],
        ["adpbetty", "someone-else"],
    ],
)
def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path, owners: list[str]):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    slug = "-".join(owners)
    bundle_dir = _build_bundle_fixture(tmp_path, name=f"owner-{slug}")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["allowed_owners"] = owners
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "outside allowlist" in combined or "FAIL:" in combined
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'sig=""\n'
        'data=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --verify) shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        '[[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '[[ -n "$data" && -f "$data" ]] || exit 1\n'
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_git_repo(repo_dir: Path) -> None:
    repo_dir.mkdir()
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    (repo_dir / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    _init_git_repo(source_repo)

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _build_ssh_bundle_fixture(tmp_path: Path) -> tuple[Path, Path, Path]:
    """Create a real SSHSIG-signed bundle export, allowed_signers file, and KRL."""
    source_repo = tmp_path / "repo-ssh"
    _init_git_repo(source_repo)

    keys_dir = tmp_path / "ssh-keys"
    keys_dir.mkdir()
    priv_key = keys_dir / "id_ed25519_vault"
    pub_key = keys_dir / "id_ed25519_vault.pub"

    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-f", str(priv_key), "-C", "vault-test"],
        check=True,
        capture_output=True,
    )

    pub_line = pub_key.read_text(encoding="utf-8").strip()
    allowed_signers = keys_dir / "allowed_signers"
    allowed_signers.write_text(f"vault-signer {pub_line}\n", encoding="utf-8")

    krl_path = keys_dir / "revoked.krl"
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key)],
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / "export-ssh"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.sig"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-n",
            "git-bundle",
            "-f",
            str(priv_key),
            str(bundle_path),
        ],
        check=True,
        capture_output=True,
    )
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "ssh",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir, allowed_signers, krl_path


def _run_verify(
    bundle_dir: Path,
    fake_bin: Path | None = None,
    extra_env: dict[str, str] | None = None,
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    if fake_bin is not None:
        env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    if extra_env:
        env.update(extra_env)
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined


@pytest.mark.parametrize(
    "owners",
    [
        ["re1Lucky365", "untrusted-org"],
        ["external-mirror"],
        ["adpbetty", "someone-else"],
    ],
)
def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path, owners: list[str]):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    slug = "-".join(owners)
    bundle_dir = _build_bundle_fixture(tmp_path, name=f"owner-{slug}")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["allowed_owners"] = owners
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "outside allowlist" in combined or "FAIL:" in combined


def test_verify_bundle_ssh_accepts_trusted_key_and_rejects_revoked_krl(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None or shutil.which("ssh-keygen") is None:
        pytest.skip("git, sha256sum, and ssh-keygen are required")

    try:
        bundle_dir, allowed_signers, krl_path = _build_ssh_bundle_fixture(tmp_path)
    except subprocess.CalledProcessError as exc:
        pytest.skip(f"OpenSSH signing/KRL unsupported in this environment: {exc}")

    ok_proc = _run_verify(
        bundle_dir,
        extra_env={
            "SIGN_MODE": "ssh",
            "SSH_ALLOWED_SIGNERS": str(allowed_signers),
            "SSH_PRINCIPAL": "vault-signer",
        },
    )
    assert ok_proc.returncode == 0, f"Expected SSH verify pass, got:\n{ok_proc.stderr}"
    assert "VERIFIED OK:" in ok_proc.stdout

    revoked_proc = _run_verify(
        bundle_dir,
        extra_env={
            "SIGN_MODE": "ssh",
            "SSH_ALLOWED_SIGNERS": str(allowed_signers),
            "SSH_REVOCATION_LIST": str(krl_path),
            "SSH_PRINCIPAL": "vault-signer",
        },
    )
    assert revoked_proc.returncode != 0, "Expected revoked SSH key to fail verification"
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_verify_bundle.py
# 1. Run workflow ordering and bundle-verification tests offline
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_verify_bundle.py

# 2. Export, sign, seal, and verify a bundle locally
chmod 0750 scripts/bundle_and_mirror.sh scripts/verify_bundle.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Audit the latest export directory offline (no remote access)
LATEST_BUNDLE="$(find ./bundle-exports -mindepth 1 -maxdepth 1 -type d | sort | tail -n 1)"
./scripts/verify_bundle.sh "$LATEST_BUNDLE"
from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py \
  tests/test_workflow_ordering.py
PROVENANCE.jsongit@github.com20git@github.com0550git@github.com0027PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $0123456789# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n'
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
test@example.invalidfrom __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        '    --batch|--yes|--armor|--no-tty) shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    for key, val in (
        ("user.email", "test@example.invalid"),
        ("user.name", "Vault Test"),
        ("commit.gpgsign", "false"),
    ):
        subprocess.run(
            ["git", "config", key, val],
            cwd=repo_dir,
            check=True,
            capture_output=True,
        )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    env["GIT_TERMINAL_PROMPT"] = "0"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    export_dir = created_dirs[0]
    assert (export_dir / "MANIFEST.sha256").is_file()
    if (export_dir / "PROVENANCE.json").exists():
        assert (export_dir / "PROVENANCE.json").stat().st_size > 0


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
5# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
3--- a/scripts/bundle_and_mirror.sh
+++ b/scripts/bundle_and_mirror.sh
@@ -1,12 +1,70 @@
 #!/usr/bin/env bash
 set -euo pipefail
+umask 027
+
+ALLOWED_OWNERS_DEFAULT="re1Lucky365,adpsnake7-beep,adpbetty"
+ALLOWED_OWNERS="${ALLOWED_OWNERS:-$ALLOWED_OWNERS_DEFAULT}"
+DRY_RUN="${DRY_RUN:-1}"
+PUSH_MODE="${PUSH_MODE:-safe}"
+SECRET_SCAN_MODE="${SECRET_SCAN_MODE:-strict}"
+SIGN_MODE="${SIGN_MODE:-gpg}"
+
+STAGE_DIR=""
+cleanup() {
+  local rc=$?
+  if [[ -n "${STAGE_DIR:-}" && -d "${STAGE_DIR:-}" ]]; then
+    rm -rf -- "$STAGE_DIR"
+  fi
+  exit "$rc"
+}
+trap cleanup EXIT
+
+require_no_symlink_path() {
+  local p="$1"
+  local label="$2"
+  if [[ -L "$p" ]]; then
+    echo "ERROR: refusing symlink for ${label}: ${p}" >&2
+    exit 2
+  fi
+}
+
+owner_is_allowed() {
+  local owner="$1"
+  local IFS=','
+  local item
+  for item in $ALLOWED_OWNERS; do
+    item="${item//[[:space:]]/}"
+    if [[ -n "$item" && "$owner" == "$item" ]]; then
+      return 0
+    fi
+  done
+  return 1
+}
+
+extract_owner_from_remote() {
+  local url="$1"
+  local owner=""
+  if [[ "$url" =~ ^git@[^:]+:([^/]+)/[^/]+(\.git)?$ ]]; then
+    owner="${BASH_REMATCH[1]}"
+  elif [[ "$url" =~ ^https?://[^/]+/([^/]+)/[^/]+(\.git)?$ ]]; then
+    owner="${BASH_REMATCH[1]}"
+  fi
+  printf '%s' "$owner"
+}
+
+SOURCE_REPO="${SOURCE_REPO:?SOURCE_REPO is required}"
+REPO_NAME="${REPO_NAME:?REPO_NAME is required}"
+OUT_ROOT="${OUT_ROOT:?OUT_ROOT is required}"
+
+require_no_symlink_path "$SOURCE_REPO" "SOURCE_REPO"
+require_no_symlink_path "$OUT_ROOT" "OUT_ROOT"
+
+if find "$SOURCE_REPO" -path '*/.git' -prune -o -type l -print -quit | grep -q .; then
+  echo "ERROR: symlink detected inside tracked/source tree: ${SOURCE_REPO}" >&2
+  exit 2
+fi
+
+if [[ "$SECRET_SCAN_MODE" == "strict" ]]; then
+  # Offline scan over tracked files only; .gitignore'd local files are excluded.
+  if git -C "$SOURCE_REPO" grep -nE -- '(BEGIN (OPENSSH|RSA|EC|DSA) PRIVATE KEY|ghp_[A-Za-z0-9]{36}|AKIA[0-9A-Z]{16})' -- ':!.gitignore' >/dev/null 2>&1; then
+    echo "Offline secret scan blocked bundle export" >&2
+    exit 3
+  fi
+  echo "Offline secret scan passed (builtin-regex)"
+fi
+
+mkdir -p -- "$OUT_ROOT"
+STAGE_DIR="$(mktemp -d "${OUT_ROOT}/.stage.${REPO_NAME}.XXXXXX")"
+BUNDLE_FILE="${STAGE_DIR}/${REPO_NAME}.bundle"
+git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all
+
+BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
+OWNER="${EXPECTED_OWNER:-re1Lucky365}"
+if ! owner_is_allowed "$OWNER"; then
+  echo "ERROR: owner not in allowlist: ${OWNER}" >&2
+  exit 4
+fi
+
+cat > "${STAGE_DIR}/PROVENANCE.json" <<EOF
+{"schema_version":1,"owner":"${OWNER}","repo":"${REPO_NAME}","bundle_sha256":"${BUNDLE_SHA}"}
+EOF
+
+if [[ "$SIGN_MODE" == "sshsig" ]]; then
+  : "${SSH_SIGNING_KEY:?SSH_SIGNING_KEY is required for sshsig}"
+  require_no_symlink_path "$SSH_SIGNING_KEY" "SSH_SIGNING_KEY"
+  ssh-keygen -Y sign -f "$SSH_SIGNING_KEY" -n git "$BUNDLE_FILE"
+else
+  gpg --batch --yes --detach-sign --output "${BUNDLE_FILE}.sig" "$BUNDLE_FILE"
+fi
+
+(
+  cd "$STAGE_DIR"
+  LC_ALL=C sha256sum "${REPO_NAME}.bundle" "PROVENANCE.json" "${REPO_NAME}.bundle.sig" > MANIFEST.sha256
+)
+chmod 0440 "${STAGE_DIR}/MANIFEST.sha256" "${STAGE_DIR}/PROVENANCE.json" "${STAGE_DIR}/${REPO_NAME}.bundle.sig"
+
+FINAL_DIR="${OUT_ROOT}/${REPO_NAME}-$(date -u +%Y%m%dT%H%M%SZ)"
+require_no_symlink_path "$FINAL_DIR" "FINAL_DIR"
+mv -- "$STAGE_DIR" "$FINAL_DIR"
+STAGE_DIR=""
+
+if [[ -n "${MIRROR_REMOTE_URL:-}" ]]; then
+  REMOTE_OWNER="$(extract_owner_from_remote "$MIRROR_REMOTE_URL")"
+  if [[ -z "$REMOTE_OWNER" ]] || ! owner_is_allowed "$REMOTE_OWNER"; then
+    echo "ERROR: refusing mirror push to unallowlisted remote owner: ${REMOTE_OWNER:-<unknown>}" >&2
+    exit 5
+  fi
+  if [[ "$DRY_RUN" == "1" ]]; then
+    echo "DRY_RUN=1: skipping push to ${MIRROR_REMOTE_URL} (owner=${REMOTE_OWNER}, mode=${PUSH_MODE})"
+  elif [[ "$PUSH_MODE" == "mirror" ]]; then
+    git -C "$SOURCE_REPO" push --prune --mirror "$MIRROR_REMOTE_URL"
+  else
+    git -C "$SOURCE_REPO" push --atomic "$MIRROR_REMOTE_URL" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
+  fi
+fi
--- a/scripts/verify_bundle.sh
+++ b/scripts/verify_bundle.sh
@@ -1,6 +1,73 @@
 #!/usr/bin/env bash
 set -euo pipefail
 
+BUNDLE_DIR="${BUNDLE_DIR:?BUNDLE_DIR is required}"
+SIGN_MODE="${SIGN_MODE:-sshsig}"
+ALLOWED_OWNERS="${ALLOWED_OWNERS:-re1Lucky365,adpsnake7-beep,adpbetty}"
+
+if [[ -L "$BUNDLE_DIR" || ! -d "$BUNDLE_DIR" ]]; then
+  echo "ERROR: BUNDLE_DIR must be a real directory: ${BUNDLE_DIR}" >&2
+  exit 2
+fi
+
+if find "$BUNDLE_DIR" -type l -print -quit | grep -q .; then
+  echo "ERROR: symlink found inside bundle directory: ${BUNDLE_DIR}" >&2
+  exit 2
+fi
+
+MANIFEST="${BUNDLE_DIR}/MANIFEST.sha256"
+PROVENANCE="${BUNDLE_DIR}/PROVENANCE.json"
+[[ -f "$MANIFEST" && -f "$PROVENANCE" ]] || {
+  echo "ERROR: missing MANIFEST.sha256 or PROVENANCE.json" >&2
+  exit 2
+}
+
+(
+  cd "$BUNDLE_DIR"
+  LC_ALL=C sha256sum -c --strict --quiet MANIFEST.sha256
+)
+
+BUNDLE_PATH="$(find "$BUNDLE_DIR" -maxdepth 1 -type f -name '*.bundle' | head -n 1)"
+[[ -n "$BUNDLE_PATH" && -f "${BUNDLE_PATH}.sig" ]] || {
+  echo "ERROR: missing bundle or detached signature" >&2
+  exit 2
+}
+
+ACTUAL_SHA="$(sha256sum "$BUNDLE_PATH" | awk '{print $1}')"
+python3 - "$PROVENANCE" "$ACTUAL_SHA" "${EXPECTED_OWNER:-}" "$ALLOWED_OWNERS" <<'PY'
+import json, sys
+prov_path, actual_sha, expected_owner, allowed_csv = sys.argv[1:5]
+data = json.load(open(prov_path, "r", encoding="utf-8"))
+allowed = {x.strip() for x in allowed_csv.split(",") if x.strip()}
+owner = data.get("owner", "")
+if owner not in allowed:
+    raise SystemExit(f"owner not allowlisted: {owner!r}")
+if expected_owner and owner != expected_owner:
+    raise SystemExit(f"owner mismatch: {owner!r} != {expected_owner!r}")
+if data.get("bundle_sha256") != actual_sha:
+    raise SystemExit("provenance bundle_sha256 mismatch")
+PY
+
+if [[ "$SIGN_MODE" == "sshsig" ]]; then
+  : "${SSH_ALLOWED_SIGNERS:?SSH_ALLOWED_SIGNERS is required}"
+  : "${SSH_SIGNER_PRINCIPAL:?SSH_SIGNER_PRINCIPAL is required}"
+  [[ ! -L "$SSH_ALLOWED_SIGNERS" && -f "$SSH_ALLOWED_SIGNERS" ]] || exit 2
+  VERIFY_ARGS=(
+    -Y verify
+    -f "$SSH_ALLOWED_SIGNERS"
+    -I "$SSH_SIGNER_PRINCIPAL"
+    -n git
+    -s "${BUNDLE_PATH}.sig"
+  )
+  if [[ -n "${SSH_KRL_FILE:-}" ]]; then
+    if [[ -L "$SSH_KRL_FILE" || ! -r "$SSH_KRL_FILE" ]]; then
+      echo "ERROR: unreadable or symlinked KRL file: ${SSH_KRL_FILE}" >&2
+      exit 2
+    fi
+    VERIFY_ARGS+=(-r "$SSH_KRL_FILE")
+  fi
+  ssh-keygen "${VERIFY_ARGS[@]}" < "$BUNDLE_PATH"
+else
+  gpg --batch --verify "${BUNDLE_PATH}.sig" "$BUNDLE_PATH"
+fi
+
+git bundle verify "$BUNDLE_PATH" >/dev/null
--- a/scripts/verify_bundle.sh
+++ b/scripts/verify_bundle.sh
@@ -1,6 +1,73 @@
 #!/usr/bin/env bash
 set -euo pipefail
 
+BUNDLE_DIR="${BUNDLE_DIR:?BUNDLE_DIR is required}"
+SIGN_MODE="${SIGN_MODE:-sshsig}"
+ALLOWED_OWNERS="${ALLOWED_OWNERS:-re1Lucky365,adpsnake7-beep,adpbetty}"
+
+if [[ -L "$BUNDLE_DIR" || ! -d "$BUNDLE_DIR" ]]; then
+  echo "ERROR: BUNDLE_DIR must be a real directory: ${BUNDLE_DIR}" >&2
+  exit 2
+fi
+
+if find "$BUNDLE_DIR" -type l -print -quit | grep -q .; then
+  echo "ERROR: symlink found inside bundle directory: ${BUNDLE_DIR}" >&2
+  exit 2
+fi
+
+MANIFEST="${BUNDLE_DIR}/MANIFEST.sha256"
+PROVENANCE="${BUNDLE_DIR}/PROVENANCE.json"
+[[ -f "$MANIFEST" && -f "$PROVENANCE" ]] || {
+  echo "ERROR: missing MANIFEST.sha256 or PROVENANCE.json" >&2
+  exit 2
+}
+
+(
+  cd "$BUNDLE_DIR"
+  LC_ALL=C sha256sum -c --strict --quiet MANIFEST.sha256
+)
+
+BUNDLE_PATH="$(find "$BUNDLE_DIR" -maxdepth 1 -type f -name '*.bundle' | head -n 1)"
+[[ -n "$BUNDLE_PATH" && -f "${BUNDLE_PATH}.sig" ]] || {
+  echo "ERROR: missing bundle or detached signature" >&2
+  exit 2
+}
+
+ACTUAL_SHA="$(sha256sum "$BUNDLE_PATH" | awk '{print $1}')"
+python3 - "$PROVENANCE" "$ACTUAL_SHA" "${EXPECTED_OWNER:-}" "$ALLOWED_OWNERS" <<'PY'
+import json, sys
+prov_path, actual_sha, expected_owner, allowed_csv = sys.argv[1:5]
+data = json.load(open(prov_path, "r", encoding="utf-8"))
+allowed = {x.strip() for x in allowed_csv.split(",") if x.strip()}
+owner = data.get("owner", "")
+if owner not in allowed:
+    raise SystemExit(f"owner not allowlisted: {owner!r}")
+if expected_owner and owner != expected_owner:
+    raise SystemExit(f"owner mismatch: {owner!r} != {expected_owner!r}")
+if data.get("bundle_sha256") != actual_sha:
+    raise SystemExit("provenance bundle_sha256 mismatch")
+PY
+
+if [[ "$SIGN_MODE" == "sshsig" ]]; then
+  : "${SSH_ALLOWED_SIGNERS:?SSH_ALLOWED_SIGNERS is required}"
+  : "${SSH_SIGNER_PRINCIPAL:?SSH_SIGNER_PRINCIPAL is required}"
+  [[ ! -L "$SSH_ALLOWED_SIGNERS" && -f "$SSH_ALLOWED_SIGNERS" ]] || exit 2
+  VERIFY_ARGS=(
+    -Y verify
+    -f "$SSH_ALLOWED_SIGNERS"
+    -I "$SSH_SIGNER_PRINCIPAL"
+    -n git
+    -s "${BUNDLE_PATH}.sig"
+  )
+  if [[ -n "${SSH_KRL_FILE:-}" ]]; then
+    if [[ -L "$SSH_KRL_FILE" || ! -r "$SSH_KRL_FILE" ]]; then
+      echo "ERROR: unreadable or symlinked KRL file: ${SSH_KRL_FILE}" >&2
+      exit 2
+    fi
+    VERIFY_ARGS+=(-r "$SSH_KRL_FILE")
+  fi
+  ssh-keygen "${VERIFY_ARGS[@]}" < "$BUNDLE_PATH"
+else
+  gpg --batch --verify "${BUNDLE_PATH}.sig" "$BUNDLE_PATH"
+fi
+
+git bundle verify "$BUNDLE_PATH" >/dev/null
2def test_verify_bundle_rejects_symlinked_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    real_allowed = tmp_path / "allowed_signers.real"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=real_allowed,
    )

    symlink_allowed = tmp_path / "allowed_signers.link"
    symlink_allowed.symlink_to(real_allowed)

    proc = _run_verify_script(bundle_dir, symlink_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected symlinked SSH_ALLOWED_SIGNERS path to be rejected"
def test_verify_bundle_rejects_symlink_inside_bundle_dir(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    outside_target = tmp_path / "outside-secret.txt"
    outside_target.write_text("outside-target\n", encoding="utf-8")
    symlink_entry = bundle_dir / "linked-artifact.txt"
    symlink_entry.symlink_to(outside_target)

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected symlink inside BUNDLE_DIR to be rejected"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "symlink" in combined.lower()


def test_verify_bundle_rejects_symlinked_krl_path(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    real_krl = tmp_path / "real.krl"
    _build_krl_for_pubkey(real_krl, pub)
    symlink_krl = tmp_path / "revoked-link.krl"
    symlink_krl.symlink_to(real_krl)

    proc = _run_verify_script(bundle_dir, allowed, krl_path=symlink_krl)
    assert proc.returncode != 0, "Expected symlinked KRL path to be rejected"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "symlink" in combined.lower()
def test_verify_bundle_rejects_missing_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_krl = tmp_path / "does_not_exist.krl"
    assert not missing_krl.exists()

    proc = _run_verify_script(bundle_dir, allowed, krl_path=missing_krl)
    assert proc.returncode != 0, "Expected missing SSH_KRL_FILE path to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "missing" in combined.lower() or "error" in combined.lower()
def test_verify_bundle_rejects_missing_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_allowed = tmp_path / "does_not_exist_allowed_signers"
    assert not missing_allowed.exists()

    proc = _run_verify_script(bundle_dir, missing_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSH_ALLOWED_SIGNERS path to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_bundle_secret_scan.py tests/test_verify_bundle.py tests/test_master_pipeline.py
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_symlink_inside_bundle_dir(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    outside_target = tmp_path / "outside-secret.txt"
    outside_target.write_text("outside-target\n", encoding="utf-8")
    (bundle_dir / "linked-artifact.txt").symlink_to(outside_target)

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0
    assert "symlink" in f"{proc.stdout}\n{proc.stderr}".lower()


def test_verify_bundle_rejects_symlinked_krl_path(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    real_krl = tmp_path / "real.krl"
    _build_krl_for_pubkey(real_krl, pub)
    symlink_krl = tmp_path / "revoked-link.krl"
    symlink_krl.symlink_to(real_krl)

    proc = _run_verify_script(bundle_dir, allowed, krl_path=symlink_krl)
    assert proc.returncode != 0


def test_verify_bundle_rejects_symlinked_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    real_allowed = tmp_path / "allowed_signers.real"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=real_allowed,
    )

    symlink_allowed = tmp_path / "allowed_signers.link"
    symlink_allowed.symlink_to(real_allowed)

    proc = _run_verify_script(bundle_dir, symlink_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0


def test_verify_bundle_rejects_missing_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_allowed = tmp_path / "does_not_exist_allowed_signers"
    proc = _run_verify_script(bundle_dir, missing_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0


def test_verify_bundle_rejects_missing_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_krl = tmp_path / "does_not_exist.krl"
    proc = _run_verify_script(bundle_dir, allowed, krl_path=missing_krl)
    assert proc.returncode != 0
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_bundle_secret_scan.py tests/test_verify_bundle.py tests/test_master_pipeline.py
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_symlink_inside_bundle_dir(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    outside_target = tmp_path / "outside-secret.txt"
    outside_target.write_text("outside-target\n", encoding="utf-8")
    (bundle_dir / "linked-artifact.txt").symlink_to(outside_target)

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0
    assert "symlink" in f"{proc.stdout}\n{proc.stderr}".lower()


def test_verify_bundle_rejects_symlinked_krl_path(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    real_krl = tmp_path / "real.krl"
    _build_krl_for_pubkey(real_krl, pub)
    symlink_krl = tmp_path / "revoked-link.krl"
    symlink_krl.symlink_to(real_krl)

    proc = _run_verify_script(bundle_dir, allowed, krl_path=symlink_krl)
    assert proc.returncode != 0


def test_verify_bundle_rejects_symlinked_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    real_allowed = tmp_path / "allowed_signers.real"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=real_allowed,
    )

    symlink_allowed = tmp_path / "allowed_signers.link"
    symlink_allowed.symlink_to(real_allowed)

    proc = _run_verify_script(bundle_dir, symlink_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0


def test_verify_bundle_rejects_missing_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_allowed = tmp_path / "does_not_exist_allowed_signers"
    proc = _run_verify_script(bundle_dir, missing_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0


def test_verify_bundle_rejects_missing_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    missing_krl = tmp_path / "does_not_exist.krl"
    proc = _run_verify_script(bundle_dir, allowed, krl_path=missing_krl)
    assert proc.returncode != 0
check_ignore.returncode64check_ignore.returncodeproc.stdout1234567890check_ignore.returncode0proc.stdout0from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        '    --batch|--yes|--armor|--no-tty) shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    for key, val in (
        ("user.email", "test@example.invalid"),
        ("user.name", "Vault Test"),
        ("commit.gpgsign", "false"),
    ):
        subprocess.run(
            ["git", "config", key, val],
            cwd=repo_dir,
            check=True,
            capture_output=True,
        )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    env["GIT_TERMINAL_PROMPT"] = "0"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    export_dir = created_dirs[0]
    assert (export_dir / "MANIFEST.sha256").is_file()
    if (export_dir / "PROVENANCE.json").exists():
        assert (export_dir / "PROVENANCE.json").stat().st_size > 0


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
mirror.sh
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
2.
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygendef test_verify_bundle_rejects_unreadable_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    unreadable_krl = tmp_path / "unreadable.krl"
    _build_krl_for_pubkey(unreadable_krl, pub)
    os.chmod(unreadable_krl, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, allowed, krl_path=unreadable_krl)
    finally:
        os.chmod(unreadable_krl, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "unreadable" in combined.lower() or "error" in combined.lower()
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)No software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
Software or vault can legally or technically record or monitor "everything worldwide" across external networks, people, or third-party systems—so the lawful, enforceable master design stays strictly scoped to the repositories, bundles, ledgers, and vault paths you own and operate (re1Lucky365, adpsnake7-beep, adpbetty, and /var/lib/adpbetty-vault).
​Your pasted block still contains the same collection-breaking drift from earlier: a stray mirror.sh line, a truncated second copy of test_verify_bundle.py (2. and an unclosed ["ssh-keygen list), and trailing SCRIPT.is / pytest lines. Below is the clean split so both test files collect and pass offline, followed by the master verification order.
​1. tests/test_bundle_secret_scan.py (Clean)
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
mirror.sh
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
0000
def test_verify_bundle_rejects_unreadable_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")
    if os.geteuid() == 0:
        pytest.skip("root bypasses 0000 file permission checks")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    unreadable_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=unreadable_allowed,
    )
    os.chmod(unreadable_allowed, 0o000)

    try:
        proc = _run_verify_script(bundle_dir, unreadable_allowed, expected_owner="re1Lucky365")
    finally:
        os.chmod(unreadable_allowed, 0o600)

    assert proc.returncode != 0, "Expected unreadable SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "unreadable" in combined.lower()
        or "permission" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
scan.py
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q \
  tests/test_master_pipeline.py \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
SCRIPT.is
def test_verify_bundle_rejects_empty_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    empty_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=empty_allowed,
    )
    empty_allowed.write_text("", encoding="utf-8")

    proc = _run_verify_script(bundle_dir, empty_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected empty SSH_ALLOWED_SIGNERS to fail closed"
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_empty_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    empty_krl = tmp_path / "empty.krl"
    empty_krl.write_bytes(b"")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=empty_krl)
    assert proc.returncode != 0, "Expected empty SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "empty" in combined.lower() or "error" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_krl_file(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    malformed_krl = tmp_path / "malformed.krl"
    malformed_krl.write_bytes(b"NOT-A-VALID-SSH-KRL-BINARY-HEADER\x00\xff\n")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=malformed_krl)
    assert proc.returncode != 0, "Expected malformed SSH_KRL_FILE to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "krl" in combined.lower() or "error" in combined.lower() or "invalid" in combined.lower()
SCRIPT.is
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_malformed_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    malformed_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=malformed_allowed,
    )
    malformed_allowed.write_text(
        "vault-signer not-a-valid-ssh-key-line\n",
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, malformed_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected malformed SSH_ALLOWED_SIGNERS to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
        or "invalid" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_mismatched_allowed_signers_principal(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )
    _write_allowed_signers(mismatched_allowed, "wrong-principal", pub)

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS principal to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "principal" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_mismatched_allowed_signers_namespace(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    mismatched_allowed = tmp_path / "allowed_signers"
    bundle_dir, _ = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=mismatched_allowed,
        principal="vault-signer",
    )

    pub_line = pub.read_text(encoding="utf-8").strip()
    key_type, key_b64 = pub_line.split()[:2]
    mismatched_allowed.write_text(
        f'vault-signer namespaces="file" {key_type} {key_b64}\n',
        encoding="utf-8",
    )

    proc = _run_verify_script(bundle_dir, mismatched_allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected mismatched SSH_ALLOWED_SIGNERS namespace to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "namespace" in combined.lower()
        or "allowed_signers" in combined.lower()
        or "ssh-keygen" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_corrupted_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    original = sig_path.read_text(encoding="utf-8")
    corrupted = original.replace("-----END SSH SIGNATURE-----", "CORRUPTED\n-----END SSH SIGNATURE-----")
    if corrupted == original:
        corrupted = original[:-16] + "CORRUPTED-SIG\n"
    sig_path.write_text(corrupted, encoding="utf-8")

    # Reseal MANIFEST.sha256 so the test isolates SSHSIG verification failure from manifest mismatch.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_path])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected corrupted SSHSIG signature to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        "ssh-keygen" in combined.lower()
        or "signature" in combined.lower()
        or "sshsig" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
def test_verify_bundle_rejects_missing_sshsig_signature(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    sig_path = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    assert sig_path.is_file()
    sig_path.unlink()

    # Reseal MANIFEST.sha256 without the signature so verification isolates the missing .sig check.
    bundle_file = bundle_dir / "adpbetty-one-way-vault.bundle"
    provenance_file = bundle_dir / "PROVENANCE.json"
    _write_manifest(bundle_dir, [bundle_file, provenance_file])

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode != 0, "Expected missing SSHSIG signature file to fail closed"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert (
        ".sig" in combined.lower()
        or "signature" in combined.lower()
        or "missing" in combined.lower()
        or "error" in combined.lower()
    )
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
Add All missing master scripts and all master Jason scripts and keys badges and permissions and license fully legal and protected globally 
PYTHONDONTWRITEBYTECODE=1 PIP_NO_INDEX=1 pytest -q tests/test_verify_bundle.py
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "schema_version": 1,
  "scope": "owned_repositories_and_vault_only",
  "vault_path": "/var/lib/adpbetty-vault",
  "allowed_owners": [
    "re1Lucky365",
    "adpsnake7-beep",
    "adpbetty"
  ],
  "defaults": {
    "dry_run": true,
    "push_mode": "safe",
    "offline_only": true,
    "reject_symlinks": true,
    "fail_closed": true
  },
  "permissions": {
    "sealed_bundles_and_sidecars": "0440",
    "keys_and_signers": "0600",
    "scripts": "0750"
  },
  "license": {
    "spdx": "MIT OR Apache-2.0"
  }
}
#!/usr/bin/env bash
# SPDX-License-Identifier: MIT OR Apache-2.0
set -euo pipefail

: "${ALLOWED_OWNERS:=re1Lucky365,adpsnake7-beep,adpbetty}"
: "${SCAN_ROOT:=${PWD}}"
: "${OUT_JSON:=artifacts/github_assets_inventory.json}"

mkdir -p "$(dirname "${OUT_JSON}")"

python3 - "${SCAN_ROOT}" "${ALLOWED_OWNERS}" "${OUT_JSON}" <<'PY'
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import subprocess
import sys

scan_root = Path(sys.argv[1]).resolve()
allowed_owners = [o.strip() for o in sys.argv[2].split(",") if o.strip()]
out_json = Path(sys.argv[3]).resolve()

repos: list[dict[str, object]] = []
for root, dirs, _files in os.walk(scan_root):
    root_path = Path(root)
    if (root_path / ".git").exists():
        dirs[:] = []
        remotes: dict[str, str] = {}
        try:
            proc = subprocess.run(
                ["git", "remote", "-v"],
                cwd=root_path,
                check=True,
                text=True,
                capture_output=True,
            )
            for line in proc.stdout.splitlines():
                parts = line.split()
                if len(parts) >= 2:
                    remotes[parts[0]] = parts[1]
        except subprocess.CalledProcessError:
            pass

        matched_owners = [
            owner for owner in allowed_owners
            if any(owner in url for url in remotes.values())
        ]
        head_sha = None
        try:
            head_sha = subprocess.run(
                ["git", "rev-parse", "HEAD"],
                cwd=root_path,
                check=True,
                text=True,
                capture_output=True,
            ).stdout.strip()
        except subprocess.CalledProcessError:
            pass

        repos.append({
            "path": str(root_path),
            "head": head_sha,
            "remotes": remotes,
            "matched_allowed_owners": matched_owners,
        })

payload = {
    "schema_version": 1,
    "scan_root": str(scan_root),
    "allowed_owners": allowed_owners,
    "repositories": sorted(repos, key=lambda r: str(r["path"])),
}
raw = (json.dumps(payload, indent=2, sort_keys=True) + "\n").encode("utf-8")
tmp = out_json.with_suffix(".tmp")
tmp.write_bytes(raw)
os.chmod(tmp, 0o640)
os.replace(tmp, out_json)
digest = hashlib.sha256(raw).hexdigest()
out_json.with_suffix(".json.sha256").write_text(f"{digest}  {out_json.name}\n", encoding="utf-8")
PY

from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        '    --batch|--yes|--armor|--no-tty) shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    for key, val in (
        ("user.email", "test@example.invalid"),
        ("user.name", "Vault Test"),
        ("commit.gpgsign", "false"),
    ):
        subprocess.run(
            ["git", "config", key, val],
            cwd=repo_dir,
            check=True,
            capture_output=True,
        )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    env["GIT_TERMINAL_PROMPT"] = "0"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    export_dir = created_dirs[0]
    assert (export_dir / "MANIFEST.sha256").is_file()
    if (export_dir / "PROVENANCE.json").exists():
        assert (export_dir / "PROVENANCE.json").stat().st_size > 0


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
mirror.sh
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "verify",
            "-f",
            str(allowed_signers),
            "-I",
            "vault-signer",
            "-n",
            "git",
            "-r",
            str(krl_path),
            "-s",
            str(sig_file),
        ],
        input=sample_file.read_bytes(),
        capture_output=True,
    )
    stderr = proc.stderr.decode("utf-8", errors="replace")
    if "unknown option -- r" in stderr or "invalid option -- 'r'" in stderr:
        return False
    return True


def _build_bundle_dir(
    tmp_path: Path,
    *,
    owner: str = "re1Lucky365",
    repo: str = "adpbetty-one-way-vault",
    signer_priv: Path,
    signer_pub: Path,
    allowed_signers: Path,
    principal: str = "vault-signer",
    tamper_manifest: bool = False,
    mismatch_provenance: bool = False,
) -> tuple[Path, Path]:
    bundle_dir = tmp_path / "bundle"
    bundle_dir.mkdir(parents=True, exist_ok=True)

    bundle_file = bundle_dir / f"{repo}.bundle"
    bundle_file.write_bytes(b"GITBUNDLE-TEST-PAYLOAD-v1\n")

    provenance = {
        "schema_version": 1,
        "owner": owner,
        "repo": repo,
        "signer_principal": principal,
        "bundle_sha256": _sha256_file(bundle_file),
        "allowed_owners": list(ALLOWED_OWNERS),
    }
    if mismatch_provenance:
        provenance["bundle_sha256"] = "0" * 64

    provenance_file = bundle_dir / "PROVENANCE.json"
    provenance_file.write_text(json.dumps(provenance, sort_keys=True) + "\n", encoding="utf-8")

    sig_file = _sign_sshsig(signer_priv, bundle_file, namespace="git")
    _write_allowed_signers(allowed_signers, principal, signer_pub)

    manifest = _write_manifest(bundle_dir, [bundle_file, provenance_file, sig_file])
    if tamper_manifest:
        manifest.write_text(
            f"{'f' * 64}  {bundle_file.name}\n",
            encoding="utf-8",
        )

    return bundle_dir, allowed_signers


def _run_verify_script(
    bundle_dir: Path,
    allowed_signers: Path,
    *,
    krl_path: Path | None = None,
    expected_owner: str = "re1Lucky365",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["BUNDLE_DIR"] = str(bundle_dir)
    env["SIGN_MODE"] = "sshsig"
    env["SSH_ALLOWED_SIGNERS"] = str(allowed_signers)
    env["SSH_SIGNER_PRINCIPAL"] = "vault-signer"
    env["ALLOWED_OWNERS"] = ",".join(ALLOWED_OWNERS)
    env["EXPECTED_OWNER"] = expected_owner
    env["OFFLINE_ONLY"] = "1"
    if krl_path is not None:
        env["SSH_KRL_FILE"] = str(krl_path)
    else:
        env.pop("SSH_KRL_FILE", None)

    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_valid_sshsig_and_allowed_signers(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="re1Lucky365",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="re1Lucky365")
    assert proc.returncode == 0, f"Expected valid bundle to pass:\n{proc.stdout}\n{proc.stderr}"


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        tamper_manifest=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
        mismatch_provenance=True,
    )

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0


def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        owner="untrusted-org",
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    proc = _run_verify_script(bundle_dir, allowed, expected_owner="untrusted-org")
    assert proc.returncode != 0


def test_verify_bundle_rejects_revoked_krl_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    priv, pub = _generate_ed25519_keypair(tmp_path / "keys", "vault_ed25519")
    allowed = tmp_path / "allowed_signers"
    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=priv,
        signer_pub=pub,
        allowed_signers=allowed,
    )

    krl_path = tmp_path / "revoked.krl"
    _build_krl_for_pubkey(krl_path, pub)

    sample = bundle_dir / "adpbetty-one-way-vault.bundle"
    sig = bundle_dir / "adpbetty-one-way-vault.bundle.sig"
    if not _supports_krl_verify(allowed, krl_path, sample, sig):
        pytest.skip("ssh-keygen in this environment does not support -Y verify -r KRL checks")

    proc = _run_verify_script(bundle_dir, allowed, krl_path=krl_path)
    assert proc.returncode != 0, "Expected revoked KRL key to fail verification"


def test_verify_bundle_rejects_untrusted_signer_key(tmp_path: Path) -> None:
    assert VERIFY_SCRIPT.is_file(), f"Missing verify script: {VERIFY_SCRIPT}"
    if shutil.which("ssh-keygen") is None:
        pytest.skip("ssh-keygen is required")

    signer_priv, signer_pub = _generate_ed25519_keypair(tmp_path / "keys", "signer")
    _, other_pub = _generate_ed25519_keypair(tmp_path / "keys", "other")
    allowed = tmp_path / "allowed_signers"

    bundle_dir, allowed = _build_bundle_dir(
        tmp_path,
        signer_priv=signer_priv,
        signer_pub=signer_pub,
        allowed_signers=allowed,
    )
    # Replace allowed_signers with a different key so signature verification must fail.
    _write_allowed_signers(allowed, "vault-signer", other_pub)

    proc = _run_verify_script(bundle_dir, allowed)
    assert proc.returncode != 0
2.
# SPDX-License-Identifier: MIT OR Apache-2.0
"""Offline pytest coverage for scripts/verify_bundle.sh with real SSHSIG and KRL checks."""

from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"
ALLOWED_OWNERS = ("re1Lucky365", "adpsnake7-beep", "adpbetty")


def _sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def _write_manifest(bundle_dir: Path, files: list[Path]) -> Path:
    manifest = bundle_dir / "MANIFEST.sha256"
    lines = [f"{_sha256_file(p)}  {p.name}" for p in sorted(files, key=lambda item: item.name)]
    manifest.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest


def _generate_ed25519_keypair(key_dir: Path, name: str) -> tuple[Path, Path]:
    key_dir.mkdir(parents=True, exist_ok=True)
    priv = key_dir / name
    pub = Path(f"{priv}.pub")
    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-C", f"{name}@local.invalid", "-f", str(priv)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert pub.is_file()
    return priv, pub


def _write_allowed_signers(path: Path, principal: str, pub_key_path: Path) -> None:
    pub_line = pub_key_path.read_text(encoding="utf-8").strip()
    parts = pub_line.split()
    key_type, key_b64 = parts[0], parts[1]
    path.write_text(f'{principal} namespaces="git" {key_type} {key_b64}\n', encoding="utf-8")


def _sign_sshsig(priv_key: Path, target: Path, namespace: str = "git") -> Path:
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-f",
            str(priv_key),
            "-n",
            namespace,
            str(target),
        ],
        check=True,
        capture_output=True,
        text=True,
    )
    sig_path = Path(f"{target}.sig")
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"
    return sig_path


def _build_krl_for_pubkey(krl_path: Path, pub_key_path: Path) -> None:
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key_path)],
        check=True,
        capture_output=True,
        text=True,
    )
    assert krl_path.is_file()


def _supports_krl_verify(allowed_signers: Path, krl_path: Path, sample_file: Path, sig_file: Path) -> bool:
    proc = subprocess.run(
        [
            "ssh-keygen
from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n'
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n'
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
mirror.shfrom __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n'
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
0mirror.sh0mirror.sh1from __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n'
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
1# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
mirror.shfrom __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n'
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()


def test_bundle_script_ignores_untracked_ignored_files(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-ignored"
    out_root = tmp_path / "exports-ignored"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    gitignore = repo_dir / ".gitignore"
    gitignore.write_text(".env.local\nsecrets/\n", encoding="utf-8")
    subprocess.run(["git", "add", ".gitignore"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add gitignore"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )

    (repo_dir / ".env.local").write_text("AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n", encoding="utf-8")
    ignored_key = repo_dir / "secrets" / "local_key.pem"
    ignored_key.parent.mkdir(parents=True, exist_ok=True)
    ignored_key.write_text(
        "-----BEGIN OPENSSH PRIVATE KEY-----\nlocal-only\n-----END OPENSSH PRIVATE KEY-----\n",
        encoding="utf-8",
    )

    check_ignore = subprocess.run(
        ["git", "check-ignore", "--quiet", ".env.local", "secrets/local_key.pem"],
        cwd=repo_dir,
        capture_output=True,
    )
    assert check_ignore.returncode == 0, "Expected fixture files to be git-ignored"

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected export to pass despite ignored files, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
2.# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
0123456789# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $# AI Safety, Provenance, and Lawful Defense Policy

1. **Scope & Ownership:** Controls apply strictly to owned/authorized repositories, accounts, datasets, and media assets. Unauthorized probing, interference, or external retaliation is prohibited.
2. **Data Minimization:** Never transmit secrets, credentials, private records, or unreleased client/studio files into external AI tools.
3. **Provenance & Integrity:** All distributable archives and bundles require SHA-256 manifests, verified signatures (GPG or SSHSIG), and pass/fail verification logs prior to publication.
4. **Least Privilege:** Default CI permissions are read-only (`contents: read`); mirroring and exports default to dry-run/safe modes and allowlisted destinations.
5. **Licensing & Attribution:** Code artifacts declare explicit licenses (e.g., MIT/Apache-2.0 dual license); creative works carry explicit terms and takedown/dispute records.
6. **Incident Response:** On suspected compromise, revoke credentials, preserve read-only evidence snapshots, rotate keys, and notify affected parties or counsel as required by law.
0027PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $0440PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $0550PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $0750PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $git@github.comgit@github.com20git@github.com2PROVENANCE.json64PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_bundle_secret_scan.py \
  tests/test_verify_bundle.py \
  tests/test_workflow_ordering.py
bundle.pyordering.pyfrom __future__ import annotations

import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
BUNDLE_SCRIPT = REPO_ROOT / "scripts" / "bundle_and_mirror.sh"


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim so signing/verification never needs a keyring."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'out=""\n'
        'sig=""\n'
        'data=""\n'
        'mode=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --detach-sign) mode="sign"; shift ;;\n'
        '    --verify) mode="verify"; shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        '    --output) shift; out="${1:-}"; shift ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        'if [[ "$mode" == "sign" ]]; then\n'
        '  [[ -n "$out" ]] || exit 1\n'
        '  printf "VALID-OFFLINE-GPG-SIG\\n" > "$out"\n'
        "  exit 0\n"
        "fi\n"
        'if [[ "$mode" == "verify" ]]; then\n'
        '  [[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '  [[ -n "$data" && -f "$data" ]] || exit 1\n'
        '  grep -q "^VALID-OFFLINE-GPG-SIG$" "$sig"\n'
        "  exit 0\n"
        "fi\n"
        "exit 1\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_repo_with_file(repo_dir: Path, rel_name: str, content: str) -> None:
    repo_dir.mkdir(parents=True, exist_ok=True)
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    target = repo_dir / rel_name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_text(content, encoding="utf-8")
    subprocess.run(["git", "add", rel_name], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "add fixture file"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _run_bundle_script(
    source_repo: Path,
    out_root: Path,
    fake_bin: Path,
    scan_mode: str = "strict",
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    env["SOURCE_REPO"] = str(source_repo)
    env["REPO_NAME"] = "adpbetty-one-way-vault"
    env["OUT_ROOT"] = str(out_root)
    env["SIGN_MODE"] = "gpg"
    env["SECRET_SCAN_MODE"] = scan_mode
    env["SECRET_SCAN_ENGINE"] = "builtin"
    env["REQUIRE_EXTERNAL_SCANNER"] = "0"
    env["DRY_RUN"] = "1"
    return subprocess.run(
        ["bash", str(BUNDLE_SCRIPT)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


@pytest.mark.parametrize(
    ("case_name", "rel_path", "secret_payload"),
    [
        (
            "private-key-pem",
            "keys/id_rsa",
            "-----BEGIN OPENSSH PRIVATE KEY-----\nfake-key-material\n-----END OPENSSH PRIVATE KEY-----\n",
        ),
        (
            "github-pat",
            "config/token.txt",
            "ghp_1234567890abcdefghijklmnopqrstuvwx\n",
        ),
        (
            "aws-access-key",
            "config/aws.env",
            "AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE\n",
        ),
    ],
)
def test_bundle_script_blocks_export_on_tracked_secret(
    tmp_path: Path,
    case_name: str,
    rel_path: str,
    secret_payload: str,
):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / f"repo-{case_name}"
    out_root = tmp_path / f"exports-{case_name}"
    _init_repo_with_file(repo_dir, rel_path, secret_payload)

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode != 0, f"Expected export to fail for {case_name}"
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Offline secret scan blocked bundle export" in combined
    created_dirs = list(out_root.iterdir()) if out_root.exists() else []
    assert created_dirs == [], f"Expected no bundle export dir on block, got: {created_dirs}"


def test_bundle_script_allows_clean_repo_export(tmp_path: Path):
    assert BUNDLE_SCRIPT.is_file(), f"Missing bundle script: {BUNDLE_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    repo_dir = tmp_path / "repo-clean"
    out_root = tmp_path / "exports-clean"
    _init_repo_with_file(repo_dir, "README.md", "clean vault repository\n")

    proc = _run_bundle_script(repo_dir, out_root, fake_bin, scan_mode="strict")

    assert proc.returncode == 0, f"Expected clean export to pass, got:\n{proc.stderr}"
    assert "Offline secret scan passed (builtin-regex)" in proc.stdout
    created_dirs = [p for p in out_root.iterdir() if p.is_dir()]
    assert len(created_dirs) == 1
    assert (created_dirs[0] / "MANIFEST.sha256").is_file()
# 1. Run workflow ordering and bundle-verification tests offline
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_verify_bundle.py

# 2. Export, sign, seal, and verify a bundle locally
chmod 0750 scripts/bundle_and_mirror.sh scripts/verify_bundle.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Audit the latest export directory offline (no remote access)
LATEST_BUNDLE="$(find ./bundle-exports -mindepth 1 -maxdepth 1 -type d | sort | tail -n 1)"
./scripts/verify_bundle.sh "$LATEST_BUNDLE"
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_verify_bundle.py
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        'sig=""\n'
        'data=""\n'
        "while [[ $# -gt 0 ]]; do\n"
        '  case "$1" in\n'
        '    --verify) shift; sig="${1:-}"; data="${2:-}"; break ;;\n'
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        '[[ -n "$sig" && -f "$sig" ]] || exit 1\n'
        '[[ -n "$data" && -f "$data" ]] || exit 1\n'
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _init_git_repo(repo_dir: Path) -> None:
    repo_dir.mkdir()
    subprocess.run(["git", "init", "-b", "main"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )
    (repo_dir / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=repo_dir, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=repo_dir,
        check=True,
        capture_output=True,
    )


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    _init_git_repo(source_repo)

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _build_ssh_bundle_fixture(tmp_path: Path) -> tuple[Path, Path, Path]:
    """Create a real SSHSIG-signed bundle export, allowed_signers file, and KRL."""
    source_repo = tmp_path / "repo-ssh"
    _init_git_repo(source_repo)

    keys_dir = tmp_path / "ssh-keys"
    keys_dir.mkdir()
    priv_key = keys_dir / "id_ed25519_vault"
    pub_key = keys_dir / "id_ed25519_vault.pub"

    subprocess.run(
        ["ssh-keygen", "-t", "ed25519", "-N", "", "-f", str(priv_key), "-C", "vault-test"],
        check=True,
        capture_output=True,
    )

    pub_line = pub_key.read_text(encoding="utf-8").strip()
    allowed_signers = keys_dir / "allowed_signers"
    allowed_signers.write_text(f"vault-signer {pub_line}\n", encoding="utf-8")

    krl_path = keys_dir / "revoked.krl"
    subprocess.run(
        ["ssh-keygen", "-k", "-f", str(krl_path), str(pub_key)],
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / "export-ssh"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.sig"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    subprocess.run(
        [
            "ssh-keygen",
            "-Y",
            "sign",
            "-n",
            "git-bundle",
            "-f",
            str(priv_key),
            str(bundle_path),
        ],
        check=True,
        capture_output=True,
    )
    assert sig_path.is_file(), f"Expected SSHSIG file at {sig_path}"

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "ssh",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir, allowed_signers, krl_path


def _run_verify(
    bundle_dir: Path,
    fake_bin: Path | None = None,
    extra_env: dict[str, str] | None = None,
) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    if fake_bin is not None:
        env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    if extra_env:
        env.update(extra_env)
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined


@pytest.mark.parametrize(
    "owners",
    [
        ["re1Lucky365", "untrusted-org"],
        ["external-mirror"],
        ["adpbetty", "someone-else"],
    ],
)
def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path, owners: list[str]):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    slug = "-".join(owners)
    bundle_dir = _build_bundle_fixture(tmp_path, name=f"owner-{slug}")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["allowed_owners"] = owners
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin=fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "outside allowlist" in combined or "FAIL:" in combined


def test_verify_bundle_ssh_accepts_trusted_key_and_rejects_revoked_krl(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None or shutil.which("ssh-keygen") is None:
        pytest.skip("git, sha256sum, and ssh-keygen are required")

    try:
        bundle_dir, allowed_signers, krl_path = _build_ssh_bundle_fixture(tmp_path)
    except subprocess.CalledProcessError as exc:
        pytest.skip(f"OpenSSH signing/KRL unsupported in this environment: {exc}")

    ok_proc = _run_verify(
        bundle_dir,
        extra_env={
            "SIGN_MODE": "ssh",
            "SSH_ALLOWED_SIGNERS": str(allowed_signers),
            "SSH_PRINCIPAL": "vault-signer",
        },
    )
    assert ok_proc.returncode == 0, f"Expected SSH verify pass, got:\n{ok_proc.stderr}"
    assert "VERIFIED OK:" in ok_proc.stdout

    revoked_proc = _run_verify(
        bundle_dir,
        extra_env={
            "SIGN_MODE": "ssh",
            "SSH_ALLOWED_SIGNERS": str(allowed_signers),
            "SSH_REVOCATION_LIST": str(krl_path),
            "SSH_PRINCIPAL": "vault-signer",
        },
    )
    assert revoked_proc.returncode != 0, "Expected revoked SSH key to fail verification"
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        "sig=\"\"\n"
        "data=\"\"\n"
        "while [[ $# -gt 0 ]]; do\n"
        "  case \"$1\" in\n"
        "    --verify) shift; sig=\"${1:-}\"; data=\"${2:-}\"; break ;;\n"
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        "[[ -n \"$sig\" && -f \"$sig\" ]] || exit 1\n"
        "[[ -n \"$data\" && -f \"$data\" ]] || exit 1\n"
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    source_repo.mkdir()

    subprocess.run(["git", "init", "-b", "main"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    (source_repo / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _run_verify(bundle_dir: Path, fake_bin: Path) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined


@pytest.mark.parametrize(
    "owners",
    [
        ["re1Lucky365", "untrusted-org"],
        ["external-mirror"],
        ["adpbetty", "someone-else"],
    ],
)
def test_verify_bundle_rejects_unallowlisted_owner(tmp_path: Path, owners: list[str]):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    slug = "-".join(owners)
    bundle_dir = _build_bundle_fixture(tmp_path, name=f"owner-{slug}")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["allowed_owners"] = owners
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "outside allowlist" in combined or "FAIL:" in combined
from __future__ import annotations

import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess

import pytest

REPO_ROOT = Path(__file__).resolve().parents[1]
VERIFY_SCRIPT = REPO_ROOT / "scripts" / "verify_bundle.sh"


def _sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _write_manifest(bundle_dir: Path, names: list[str]) -> Path:
    lines = []
    for name in names:
        digest = _sha256_file(bundle_dir / name)
        lines.append(f"{digest}  {name}")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    manifest_path.write_text("\n".join(lines) + "\n", encoding="utf-8")
    return manifest_path


def _install_fake_gpg(bin_dir: Path) -> None:
    """Create a minimal offline gpg shim that accepts valid detached signatures."""
    gpg_shim = bin_dir / "gpg"
    gpg_shim.write_text(
        "#!/usr/bin/env bash\n"
        "set -euo pipefail\n"
        "sig=\"\"\n"
        "data=\"\"\n"
        "while [[ $# -gt 0 ]]; do\n"
        "  case \"$1\" in\n"
        "    --verify) shift; sig=\"${1:-}\"; data=\"${2:-}\"; break ;;\n"
        "    *) shift ;;\n"
        "  esac\n"
        "done\n"
        "[[ -n \"$sig\" && -f \"$sig\" ]] || exit 1\n"
        "[[ -n \"$data\" && -f \"$data\" ]] || exit 1\n"
        "grep -q '^VALID-OFFLINE-GPG-SIG$' \"$sig\"\n",
        encoding="utf-8",
    )
    gpg_shim.chmod(0o750)


def _build_bundle_fixture(tmp_path: Path, name: str = "valid") -> Path:
    source_repo = tmp_path / f"repo-{name}"
    source_repo.mkdir()

    subprocess.run(["git", "init", "-b", "main"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "config", "user.email", "test@example.invalid"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    subprocess.run(
        ["git", "config", "user.name", "Vault Test"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )
    (source_repo / "README.md").write_text("adpbetty vault fixture\n", encoding="utf-8")
    subprocess.run(["git", "add", "README.md"], cwd=source_repo, check=True, capture_output=True)
    subprocess.run(
        ["git", "commit", "-m", "initial commit"],
        cwd=source_repo,
        check=True,
        capture_output=True,
    )

    bundle_dir = tmp_path / f"export-{name}"
    bundle_dir.mkdir()
    bundle_name = "adpbetty-one-way-vault.bundle"
    sig_name = f"{bundle_name}.asc"
    prov_name = "PROVENANCE.json"

    bundle_path = bundle_dir / bundle_name
    sig_path = bundle_dir / sig_name
    prov_path = bundle_dir / prov_name

    subprocess.run(
        ["git", "-C", str(source_repo), "bundle", "create", str(bundle_path), "--all"],
        check=True,
        capture_output=True,
    )
    sig_path.write_text("VALID-OFFLINE-GPG-SIG\n", encoding="utf-8")

    provenance = {
        "schema": "adpbetty.bundle.provenance/v1",
        "created_utc": "20261220T193700Z",
        "repo_name": "adpbetty-one-way-vault",
        "license_spdx": "MIT OR Apache-2.0",
        "sign_mode": "gpg",
        "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
        "bundle_file": bundle_name,
        "bundle_sha256": _sha256_file(bundle_path),
        "signature_file": sig_name,
        "signature_sha256": _sha256_file(sig_path),
    }
    prov_path.write_text(json.dumps(provenance, indent=2) + "\n", encoding="utf-8")
    _write_manifest(bundle_dir, [bundle_name, sig_name, prov_name])
    return bundle_dir


def _run_verify(bundle_dir: Path, fake_bin: Path) -> subprocess.CompletedProcess[str]:
    env = os.environ.copy()
    env["PATH"] = f"{fake_bin}:{env.get('PATH', '')}"
    return subprocess.run(
        ["bash", str(VERIFY_SCRIPT), str(bundle_dir)],
        cwd=REPO_ROOT,
        env=env,
        text=True,
        capture_output=True,
    )


def test_verify_bundle_accepts_valid_fixture(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="valid")
    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode == 0, f"Expected pass, got stderr:\n{proc.stderr}"
    assert "VERIFIED OK:" in proc.stdout


def test_verify_bundle_rejects_tampered_manifest(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="tampered-manifest")
    manifest_path = bundle_dir / "MANIFEST.sha256"
    original = manifest_path.read_text(encoding="utf-8")
    first_digest, rest = original.split(" ", 1)
    flipped = ("0" if first_digest[0] != "0" else "1") + first_digest[1:]
    manifest_path.write_text(f"{flipped} {rest}", encoding="utf-8")

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "FAILED" in combined or "sha256sum" in combined or "FAIL:" in combined


def test_verify_bundle_rejects_mismatched_provenance(tmp_path: Path):
    assert VERIFY_SCRIPT.is_file(), f"Missing verifier script: {VERIFY_SCRIPT}"
    if shutil.which("git") is None or shutil.which("sha256sum") is None:
        pytest.skip("git and sha256sum are required")

    fake_bin = tmp_path / "bin"
    fake_bin.mkdir()
    _install_fake_gpg(fake_bin)

    bundle_dir = _build_bundle_fixture(tmp_path, name="mismatched-provenance")
    prov_path = bundle_dir / "PROVENANCE.json"
    prov_data = json.loads(prov_path.read_text(encoding="utf-8"))
    prov_data["bundle_sha256"] = "f" * 64
    prov_path.write_text(json.dumps(prov_data, indent=2) + "\n", encoding="utf-8")

    # Re-seal MANIFEST.sha256 so the test isolates provenance mismatch rather than manifest drift
    _write_manifest(
        bundle_dir,
        [
            prov_data["bundle_file"],
            prov_data["signature_file"],
            "PROVENANCE.json",
        ],
    )

    proc = _run_verify(bundle_dir, fake_bin)

    assert proc.returncode != 0
    combined = f"{proc.stdout}\n{proc.stderr}"
    assert "Bundle SHA-256 mismatch" in combined or "FAIL:" in combined
chmod 0750 scripts/verify_bundle.sh

# GPG-signed bundle export
./scripts/verify_bundle.sh ./bundle-exports/adpbetty-one-way-vault-20261220T190000Z

# SSHSIG-signed bundle export with optional revocation list (KRL)
SSH_ALLOWED_SIGNERS=~/.ssh/allowed_signers \
SSH_REVOCATION_LIST=~/.ssh/revoked_keys \
./scripts/verify_bundle.sh ./bundle-exports/adpbetty-one-way-vault-20261220T190000Z
#!/usr/bin/env bash
# Standalone offline verifier for sealed Git bundle export directories.
# Validates MANIFEST.sha256, PROVENANCE.json, GPG or SSHSIG signatures,
# and git bundle integrity without touching any remote.
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

BUNDLE_DIR="${1:-}"
[[ -n "$BUNDLE_DIR" ]] || {
    echo "Usage: $0 <bundle-export-dir>" >&2
    exit 2
}

# Optional verification overrides
SIGN_MODE="${SIGN_MODE:-}"                        # auto | gpg | ssh
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"
SSH_REVOCATION_LIST="${SSH_REVOCATION_LIST:-}"
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"
SSH_PRINCIPAL="${SSH_PRINCIPAL:-*}"
EXPECTED_LICENSE="${EXPECTED_LICENSE:-MIT OR Apache-2.0}"
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

die() { echo "FAIL: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

require_cmd sha256sum
require_cmd git
require_cmd python3

reject_symlink "$BUNDLE_DIR"
[[ -d "$BUNDLE_DIR" ]] || die "Bundle directory does not exist: $BUNDLE_DIR"

MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

for req in "$MANIFEST_FILE" "$PROVENANCE_FILE"; do
    reject_symlink "$req"
    [[ -f "$req" ]] || die "Missing required artifact: $req"
done

# --- 1. Parse & Validate PROVENANCE.json ---
info "Validating PROVENANCE.json schema and ownership metadata"
PROVENANCE_META="$(
    python3 - "$PROVENANCE_FILE" "$EXPECTED_LICENSE" "${ALLOWED_OWNERS[@]}" <<'PY'
import json
import sys

prov_path, expected_license, *allowed_owners = sys.argv[1:]
allowed_set = set(allowed_owners)

with open(prov_path, "r", encoding="utf-8") as f:
    data = json.load(f)

if not isinstance(data, dict):
    raise SystemExit("PROVENANCE.json must be a JSON object")

if data.get("schema") != "adpbetty.bundle.provenance/v1":
    raise SystemExit(f"Unexpected provenance schema: {data.get('schema')!r}")

if data.get("license_spdx") != expected_license:
    raise SystemExit(
        f"License mismatch: expected {expected_license!r}, got {data.get('license_spdx')!r}"
    )

sign_mode = data.get("sign_mode")
if sign_mode not in ("gpg", "ssh"):
    raise SystemExit(f"Invalid sign_mode in PROVENANCE.json: {sign_mode!r}")

owners = data.get("allowed_owners")
if not isinstance(owners, list) or not owners or not all(isinstance(o, str) for o in owners):
    raise SystemExit("allowed_owners must be a non-empty list of strings")

outside = sorted(set(owners) - allowed_set)
if outside:
    raise SystemExit(f"Provenance lists owners outside allowlist: {outside}")

for key in ("bundle_file", "bundle_sha256", "signature_file", "signature_sha256"):
    val = data.get(key)
    if not isinstance(val, str) or not val or "/" in val or "\\" in val:
        raise SystemExit(f"Invalid or unsafe filename/digest in {key}: {val!r}")

print(
    "\t".join([
        sign_mode,
        data["bundle_file"],
        data["bundle_sha256"].lower(),
        data["signature_file"],
        data["signature_sha256"].lower(),
    ])
)
PY
)"

IFS=$'\t' read -r PROV_SIGN_MODE BUNDLE_NAME PROV_BUNDLE_SHA SIG_NAME PROV_SIG_SHA <<< "$PROVENANCE_META"

MODE="${SIGN_MODE:-$PROV_SIGN_MODE}"
[[ "$MODE" == "$PROV_SIGN_MODE" ]] || die "SIGN_MODE ($MODE) disagrees with PROVENANCE.json ($PROV_SIGN_MODE)"

BUNDLE_FILE="${BUNDLE_DIR}/${BUNDLE_NAME}"
SIG_FILE="${BUNDLE_DIR}/${SIG_NAME}"
PROV_NAME="$(basename "$PROVENANCE_FILE")"

for art in "$BUNDLE_FILE" "$SIG_FILE"; do
    reject_symlink "$art"
    [[ -f "$art" ]] || die "Missing referenced artifact: $art"
done

# --- 2. Verify MANIFEST.sha256 Covers All Artifacts ---
info "Verifying MANIFEST.sha256 coverage and checksums"
python3 - "$MANIFEST_FILE" "$BUNDLE_NAME" "$SIG_NAME" "$PROV_NAME" <<'PY'
import sys

manifest_path, *required = sys.argv[1:]
seen = set()

with open(manifest_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\r\n")
        if not line:
            continue
        parts = line.split("  ", 1)
        if len(parts) != 2:
            parts = line.split(" *", 1)
        if len(parts) != 2:
            raise SystemExit(f"Malformed manifest line: {line!r}")
        digest, fname = parts
        if len(digest) != 64 or any(c not in "0123456789abcdefABCDEF" for c in digest):
            raise SystemExit(f"Invalid SHA-256 digest for {fname}: {digest}")
        seen.add(fname)

missing = [name for name in required if name not in seen]
if missing:
    raise SystemExit(f"MANIFEST.sha256 missing required entries: {missing}")
PY

(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "MANIFEST.sha256"
)

# --- 3. Cross-Check PROVENANCE.json Digests Against Actual Files ---
info "Cross-checking PROVENANCE.json digests"
ACTUAL_BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print tolower($1)}')"
ACTUAL_SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print tolower($1)}')"

[[ "$ACTUAL_BUNDLE_SHA" == "$PROV_BUNDLE_SHA" ]] \
    || die "Bundle SHA-256 mismatch (provenance=${PROV_BUNDLE_SHA}, actual=${ACTUAL_BUNDLE_SHA})"
[[ "$ACTUAL_SIG_SHA" == "$PROV_SIG_SHA" ]] \
    || die "Signature SHA-256 mismatch (provenance=${PROV_SIG_SHA}, actual=${ACTUAL_SIG_SHA})"

# --- 4. Verify Cryptographic Signature (GPG or SSHSIG) ---
if [[ "$MODE" == "gpg" ]]; then
    require_cmd gpg
    info "Verifying GPG detached signature: $SIG_NAME"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
elif [[ "$MODE" == "ssh" ]]; then
    require_cmd ssh-keygen
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required for SSHSIG verification"
    reject_symlink "$SSH_ALLOWED_SIGNERS"
    [[ -f "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS not found: $SSH_ALLOWED_SIGNERS"

    SSH_ARGS=(-Y verify -f "$SSH_ALLOWED_SIGNERS" -I "$SSH_PRINCIPAL" -n "$SSH_NAMESPACE" -s "$SIG_FILE")
    if [[ -n "$SSH_REVOCATION_LIST" ]]; then
        reject_symlink "$SSH_REVOCATION_LIST"
        [[ -f "$SSH_REVOCATION_LIST" ]] || die "SSH_REVOCATION_LIST not found: $SSH_REVOCATION_LIST"
        SSH_ARGS+=(-r "$SSH_REVOCATION_LIST")
    fi

    info "Verifying SSHSIG signature: $SIG_NAME"
    ssh-keygen "${SSH_ARGS[@]}" < "$BUNDLE_FILE"
else
    die "Unsupported verification mode: $MODE"
fi

# --- 5. Verify Git Bundle Integrity ---
info "Verifying Git bundle integrity: $BUNDLE_NAME"
git bundle verify "$BUNDLE_FILE"

info "VERIFIED OK: $BUNDLE_DIR (mode=${MODE}, sha256=${ACTUAL_BUNDLE_SHA:0:12}...)"
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for all
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
#!/usr/bin/env bash
# Hardened Git bundle export, signing (GPG or SSHSIG), SHA-256 sealing,
# verification, and allowlisted mirroring for owned accounts:
#   re1Lucky365, adpsnake7-beep, adpbetty
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"
PROVENANCE_FILE="${BUNDLE_DIR}/PROVENANCE.json"

# Signing mode: "gpg" (default) or "ssh" (SSHSIG via ssh-keygen)
SIGN_MODE="${SIGN_MODE:-gpg}"
GPG_KEY_ID="${GPG_KEY_ID:-}"
SSH_SIGNING_KEY="${SSH_SIGNING_KEY:-}"          # Path to private key for signing
SSH_ALLOWED_SIGNERS="${SSH_ALLOWED_SIGNERS:-}"  # Path to allowed_signers for verify
SSH_NAMESPACE="${SSH_NAMESPACE:-git-bundle}"

case "$SIGN_MODE" in
    gpg) SIG_FILE="${BUNDLE_FILE}.asc" ;;
    ssh) SIG_FILE="${BUNDLE_FILE}.sig" ;;
    *)   echo "ERROR: Unsupported SIGN_MODE: $SIGN_MODE" >&2; exit 1 ;;
esac

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Space-separated GitHub SSH or HTTPS .git URLs belonging to ALLOWED_OWNERS
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"         # 1 = verify only, 0 = push
PUSH_MODE="${PUSH_MODE:-safe}"    # "safe" (branches + tags) or "mirror" (destructive full mirror)

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }
require_cmd() { command -v "$1" >/dev/null 2>&1 || die "Missing required command: $1"; }

reject_symlink() {
    local p="$1"
    [[ ! -L "$p" ]] || die "Refusing symlinked path: $p"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        [[ "$owner" == "$allowed" ]] && return 0
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

json_escape() {
    local s="$1"
    s="${s//\\/\\\\}"
    s="${s//\"/\\\"}"
    printf '%s' "$s"
}

# --- Preflight ---
require_cmd git
require_cmd sha256sum
[[ "$SIGN_MODE" == "gpg" ]] && require_cmd gpg
[[ "$SIGN_MODE" == "ssh" ]] && require_cmd ssh-keygen

reject_symlink "$SOURCE_REPO"
reject_symlink "$OUT_ROOT"
[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle (--all) from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. Sign Bundle ---
if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Signing bundle with GPG (detached ASCII armor)"
    GPG_ARGS=(--batch --yes --armor --detach-sign --output "$SIG_FILE")
    [[ -n "$GPG_KEY_ID" ]] && GPG_ARGS+=(--local-user "$GPG_KEY_ID")
    gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"
else
    [[ -n "$SSH_SIGNING_KEY" ]] || die "SSH_SIGNING_KEY is required when SIGN_MODE=ssh"
    info "Signing bundle with SSHSIG"
    ssh-keygen -Y sign -n "$SSH_NAMESPACE" -f "$SSH_SIGNING_KEY" "$BUNDLE_FILE"
    [[ -f "${BUNDLE_FILE}.sig" ]] || die "Expected SSH signature ${BUNDLE_FILE}.sig"
fi

# --- 3. Compute Digests & Write Provenance + Manifest ---
BUNDLE_SHA="$(sha256sum "$BUNDLE_FILE" | awk '{print $1}')"
SIG_SHA="$(sha256sum "$SIG_FILE" | awk '{print $1}')"

cat > "$PROVENANCE_FILE" <<EOF
{
  "schema": "adpbetty.bundle.provenance/v1",
  "created_utc": "$(json_escape "$TIMESTAMP")",
  "repo_name": "$(json_escape "$REPO_NAME")",
  "license_spdx": "MIT OR Apache-2.0",
  "sign_mode": "$(json_escape "$SIGN_MODE")",
  "allowed_owners": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "bundle_file": "$(json_escape "$(basename "$BUNDLE_FILE")")",
  "bundle_sha256": "$BUNDLE_SHA",
  "signature_file": "$(json_escape "$(basename "$SIG_FILE")")",
  "signature_sha256": "$SIG_SHA"
}
EOF

(
    cd "$BUNDLE_DIR"
    sha256sum \
        "$(basename "$BUNDLE_FILE")" \
        "$(basename "$SIG_FILE")" \
        "$(basename "$PROVENANCE_FILE")" \
        > "$(basename "$MANIFEST_FILE")"
)

# Lock artifacts read-only (0440) and directory (0550)
chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$PROVENANCE_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

if [[ "$SIGN_MODE" == "gpg" ]]; then
    info "Verifying GPG detached signature"
    gpg --batch --verify "$SIG_FILE" "$BUNDLE_FILE"
else
    [[ -n "$SSH_ALLOWED_SIGNERS" ]] || die "SSH_ALLOWED_SIGNERS is required to verify SIGN_MODE=ssh"
    info "Verifying SSHSIG signature"
    ssh-keygen -Y verify -f "$SSH_ALLOWED_SIGNERS" -I "*" -n "$SSH_NAMESPACE" -s "$SIG_FILE" < "$BUNDLE_FILE"
fi

info "Verifying Git bundle integrity"
git bundle verify "$BUNDLE_FILE"

info "Sealed and verified bundle at: $BUNDLE_DIR"

# --- 5. Import into Allowlisted Owned Mirrors ---
[[ -n "$MIRROR_TARGETS" ]] || { info "No MIRROR_TARGETS set; stopping after verification."; exit 0; }

read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] (PUSH_MODE=${PUSH_MODE}) Would push verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" show-ref --heads --tags | head -n 20
    elif [[ "$PUSH_MODE" == "mirror" ]]; then
        info "Mirroring (destructive) verified bundle to: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    else
        info "Pushing branches and tags to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --prune "$target" 'refs/heads/*:refs/heads/*' 'refs/tags/*:refs/tags/*'
    fi
done

info "Mirror workflow complete."
# 1. Offline pytest suite (workflow ordering, master pipeline, quarantine bundle)
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py

# 2. Create, sign, hash, and verify bundle locally
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh

# 3. Dry run against owned GitHub accounts
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh

# 4. Push only after dry run passes
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 PUSH_MODE=safe ./scripts/bundle_and_mirror.sh
pipeline.pyexport.pyPYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything 
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Let's find all and fix everything and make it better and more powerful and sophisticated and secure and clean and honest and fair and just and lawful and equal and lawful and safe and secure and protected legally worldwide for allMIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v \
  tests/test_workflow_ordering.py \
  tests/test_master_pipeline.py \
  tests/test_quarantine_bundle_export.py
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.
#!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
chmod 0750 scripts/bundle_and_mirror.sh
SOURCE_REPO=. OUT_ROOT=./bundle-exports ./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
git@github.com
mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=1 \
./scripts/bundle_and_mirror.sh
MIRROR_TARGETS="git@github.com:re1Lucky365/adpbetty-one-way-vault.git git@github.com:adpbetty/adpbetty-one-way-vault.git" \
DRY_RUN=0 \
./scripts/bundle_and_mirror.sh
Yes everything #!/usr/bin/env bash
# Create, sign, hash-manifest, verify, and mirror a Git bundle
# strictly to owned GitHub accounts (re1Lucky365, adpsnake7-beep, adpbetty).
# License: MIT OR Apache-2.0

set -euo pipefail
umask 0027

# --- Configuration ---
SOURCE_REPO="${SOURCE_REPO:-.}"
REPO_NAME="${REPO_NAME:-$(basename "$(cd "$SOURCE_REPO" && pwd)")}"
OUT_ROOT="${OUT_ROOT:-./bundle-exports}"
TIMESTAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_DIR="${OUT_ROOT}/${REPO_NAME}-${TIMESTAMP}"
BUNDLE_FILE="${BUNDLE_DIR}/${REPO_NAME}.bundle"
SIG_FILE="${BUNDLE_FILE}.asc"
MANIFEST_FILE="${BUNDLE_DIR}/MANIFEST.sha256"

# Optional GPG key fingerprint (leave empty to use default signing key)
GPG_KEY_ID="${GPG_KEY_ID:-}"

# Owned accounts allowlist — fail closed on anything else
ALLOWED_OWNERS=("re1Lucky365" "adpsnake7-beep" "adpbetty")

# Override via env, e.g.:
#   MIRROR_TARGETS="git@github.com:re1Lucky365/my-repo.git git@github.com:adpbetty/my-repo.git"
MIRROR_TARGETS="${MIRROR_TARGETS:-}"
DRY_RUN="${DRY_RUN:-1}"   # 1 = verify only, 0 = actually push to mirrors

# --- Helpers ---
die() { echo "ERROR: $*" >&2; exit 1; }
info() { echo "==> $*"; }

require_cmd() {
    command -v "$1" >/dev/null 2>&1 || die "Required command not found: $1"
}

check_owner_allowlist() {
    local url="$1"
    local owner=""

    if [[ "$url" =~ ^git@github\.com:([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    elif [[ "$url" =~ ^https://github\.com/([^/]+)/[^/]+\.git$ ]]; then
        owner="${BASH_REMATCH[1]}"
    else
        die "Refusing unrecognized mirror URL format: $url"
    fi

    for allowed in "${ALLOWED_OWNERS[@]}"; do
        if [[ "$owner" == "$allowed" ]]; then
            return 0
        fi
    done
    die "Refusing mirror target outside owned allowlist (${ALLOWED_OWNERS[*]}): $url"
}

# --- Preflight ---
require_cmd git
require_cmd gpg
require_cmd sha256sum

[[ -d "${SOURCE_REPO}/.git" ]] || git -C "$SOURCE_REPO" rev-parse --is-bare-repository >/dev/null 2>&1 \
    || die "SOURCE_REPO is not a valid Git repository: $SOURCE_REPO"

[[ ! -e "$BUNDLE_DIR" ]] || die "Output directory already exists: $BUNDLE_DIR"
mkdir -p "$BUNDLE_DIR"

# --- 1. Create Git Bundle ---
info "Creating Git bundle from $SOURCE_REPO"
git -C "$SOURCE_REPO" bundle create "$BUNDLE_FILE" --all

# --- 2. GPG-Sign the Bundle ---
info "Signing bundle with GPG"
GPG_ARGS=(--armor --detach-sign --output "$SIG_FILE")
if [[ -n "$GPG_KEY_ID" ]]; then
    GPG_ARGS+=(--local-user "$GPG_KEY_ID")
fi
gpg "${GPG_ARGS[@]}" "$BUNDLE_FILE"

# --- 3. Write Read-Only MANIFEST.sha256 ---
info "Generating MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum "$(basename "$BUNDLE_FILE")" "$(basename "$SIG_FILE")" > "$(basename "$MANIFEST_FILE")"
)

chmod 0440 "$BUNDLE_FILE" "$SIG_FILE" "$MANIFEST_FILE"
chmod 0550 "$BUNDLE_DIR"

# --- 4. Fail-Closed Verification ---
info "Verifying MANIFEST.sha256"
(
    cd "$BUNDLE_DIR"
    sha256sum --check --strict "$(basename "$MANIFEST_FILE")"
)

info "Verifying GPG detached signature"
gpg --verify "$SIG_FILE" "$BUNDLE_FILE"

info "Verifying Git bundle integrity and prerequisites"
git -C "$SOURCE_REPO" bundle verify "$BUNDLE_FILE"

info "Bundle sealed and verified at: $BUNDLE_DIR"

# --- 5. Import into Owned GitHub Mirrors ---
if [[ -z "$MIRROR_TARGETS" ]]; then
    info "No MIRROR_TARGETS set; skipping mirror import."
    exit 0
fi

# Validate every target against the allowlist before pushing any
read -r -a TARGET_ARRAY <<< "$MIRROR_TARGETS"
for target in "${TARGET_ARRAY[@]}"; do
    check_owner_allowlist "$target"
done

STAGING_DIR="$(mktemp -d)"
trap 'rm -rf "$STAGING_DIR"' EXIT

info "Cloning verified bundle into isolated bare staging repo"
git clone --bare "$BUNDLE_FILE" "${STAGING_DIR}/mirror.git"

for target in "${TARGET_ARRAY[@]}"; do
    if [[ "$DRY_RUN" == "1" ]]; then
        info "[DRY_RUN=1] Would push verified bundle to: $target"
    else
        info "Pushing verified bundle to owned mirror: $target"
        git -C "${STAGING_DIR}/mirror.git" push --mirror "$target"
    fi
done

info "Done."
Draft a shell script that creates a signed git bundle with a SHA-256 manifest and verifies it before importing into my owned GitHub mirror repositories.PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_workflow_ordering.py
from pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_document(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        if not isinstance(data, dict):
            raise AssertionError("Workflow must parse to a top-level mapping")
        jobs = data.get("jobs")
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return {"__parsed__": data, "__raw_text__": text}
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _load_workflow_jobs(path: Path) -> dict:
    doc = _load_workflow_document(path)
    if "__parsed__" in doc:
        return doc["__parsed__"]["jobs"]
    return {"__raw_text__": doc["__raw_text__"]}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _assert_top_level_contents_read_permissions(doc: dict) -> None:
    if "__parsed__" in doc:
        perms = doc["__parsed__"].get("permissions")
        assert isinstance(perms, dict), (
            f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions' mapping"
        )
        contents_perm = perms.get("contents")
        assert contents_perm == "read", (
            f"Workflow {WORKFLOW_PATH} must declare top-level permissions.contents: read; "
            f"got {contents_perm!r}"
        )
        return

    raw = doc["__raw_text__"]
    block_match = re.search(
        r"^permissions:\s*\n((?:  [^\n]*\n?)*)",
        raw,
        flags=re.MULTILINE,
    )
    assert block_match, (
        f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions:' block"
    )
    block = block_match.group(1)
    assert re.search(r"^\s{2}contents:\s*read\s*$", block, flags=re.MULTILINE), (
        f"Workflow {WORKFLOW_PATH} must set top-level permissions.contents: read"
    )


def _assert_no_job_elevates_contents_write(doc: dict) -> None:
    if "__parsed__" in doc:
        jobs = doc["__parsed__"].get("jobs", {})
        assert isinstance(jobs, dict)
        for job_name, job_cfg in jobs.items():
            if not isinstance(job_cfg, dict):
                continue
            perms = job_cfg.get("permissions")
            if isinstance(perms, str):
                assert perms not in {"write", "write-all"}, (
                    f"Job '{job_name}' must not elevate permissions to '{perms}'"
                )
            elif isinstance(perms, dict):
                contents_perm = perms.get("contents")
                assert contents_perm != "write", (
                    f"Job '{job_name}' must not override permissions.contents to 'write'"
                )
        return

    raw = doc["__raw_text__"]
    jobs_match = re.search(r"^jobs:\s*\n(.*)", raw, flags=re.MULTILINE | re.DOTALL)
    assert jobs_match, "Workflow missing top-level 'jobs:' section"
    jobs_section = jobs_match.group(1)

    for match in re.finditer(
        r"^  ([A-Za-z0-9_-]+):\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
        jobs_section,
        flags=re.MULTILINE | re.DOTALL,
    ):
        job_name = match.group(1)
        block = match.group(2)
        if re.search(r"^\s{4}permissions:\s*(write|write-all)\s*$", block, flags=re.MULTILINE):
            raise AssertionError(f"Job '{job_name}' must not elevate permissions to write")
        perm_block = re.search(
            r"^\s{4}permissions:\s*\n((?:\s{6,}[^\n]*\n?)*)",
            block,
            flags=re.MULTILINE,
        )
        if perm_block and re.search(
            r"^\s{6,}contents:\s*write\s*$",
            perm_block.group(1),
            flags=re.MULTILINE,
        ):
            raise AssertionError(
                f"Job '{job_name}' must not override permissions.contents to 'write'"
            )


def _find_dependency_cycles(adjacency: dict[str, list[str]]) -> list[list[str]]:
    """Detect cycles in a job -> needs adjacency map using 3-color DFS."""
    state: dict[str, int] = {}
    stack: list[str] = []
    cycles: list[list[str]] = []

    def dfs(node: str) -> None:
        state[node] = 1
        stack.append(node)
        for dep in adjacency.get(node, []):
            dep_state = state.get(dep, 0)
            if dep_state == 1:
                cycle_start = stack.index(dep)
                cycles.append([*stack[cycle_start:], dep])
            elif dep_state == 0:
                dfs(dep)
        stack.pop()
        state[node] = 2

    for job_name in adjacency:
        if state.get(job_name, 0) == 0:
            dfs(job_name)

    return cycles


def _find_dangling_needs(adjacency: dict[str, list[str]]) -> list[tuple[str, str]]:
    """Return (job_name, missing_dep) pairs for any needs entry not in jobs."""
    defined_jobs = set(adjacency.keys())
    dangling: list[tuple[str, str]] = []
    for job_name, deps in adjacency.items():
        for dep in deps:
            if dep not in defined_jobs:
                dangling.append((job_name, dep))
    return dangling


def _extract_raw_needs_adjacency(raw: str) -> dict[str, list[str]]:
    adjacency: dict[str, list[str]] = {}
    current_job: str | None = None
    in_needs_block = False

    for line in raw.splitlines():
        job_match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
        if job_match:
            current_job = job_match.group(1)
            adjacency.setdefault(current_job, [])
            in_needs_block = False
            continue
        if current_job is None:
            continue

        inline_match = re.match(r"^\s{4}needs:\s*\[([^\]]*)\]\s*$", line)
        if inline_match:
            items = [x.strip().strip("'\"") for x in inline_match.group(1).split(",") if x.strip()]
            adjacency[current_job].extend(items)
            in_needs_block = False
            continue

        scalar_match = re.match(r"^\s{4}needs:\s*([A-Za-z0-9_-]+)\s*$", line)
        if scalar_match:
            adjacency[current_job].append(scalar_match.group(1))
            in_needs_block = False
            continue

        if re.match(r"^\s{4}needs:\s*$", line):
            in_needs_block = True
            continue

        if in_needs_block:
            list_match = re.match(r"^\s{6}-\s*([A-Za-z0-9_-]+)\s*$", line)
            if list_match:
                adjacency[current_job].append(list_match.group(1))
            elif not re.match(r"^\s{6,}", line):
                in_needs_block = False

    return adjacency


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = _normalize_needs(job.get("needs"))
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def _is_downstream_release_or_packaging_job(job_name: str, job_cfg: dict) -> bool:
    if job_name in REQUIRED_QUARANTINE_JOBS or job_name == "preflight-tools":
        return False

    name_lower = job_name.lower()
    if any(token in name_lower for token in DOWNSTREAM_GATE_TOKENS):
        return True

    needs = set(_normalize_needs(job_cfg.get("needs")))
    return bool(needs & set(REQUIRED_QUARANTINE_JOBS))


def test_workflow_declares_top_level_readonly_contents_permissions():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_top_level_contents_read_permissions(doc)


def test_no_job_elevates_contents_permissions_to_write():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_no_job_elevates_contents_write(doc)


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )


def test_downstream_release_and_packaging_jobs_wait_on_both_quarantine_suites():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        for line in raw.splitlines():
            match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
            if not match:
                continue
            job_name = match.group(1)
            if any(token in job_name.lower() for token in DOWNSTREAM_GATE_TOKENS):
                block_match = re.search(
                    rf"^  {re.escape(job_name)}:\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
                    raw,
                    flags=re.MULTILINE | re.DOTALL,
                )
                block = block_match.group(1) if block_match else ""
                for req in REQUIRED_QUARANTINE_JOBS:
                    assert req in block, (
                        f"Downstream job '{job_name}' must list '{req}' in needs"
                    )
        return

    downstream_jobs = {
        name: cfg
        for name, cfg in jobs.items()
        if isinstance(cfg, dict) and _is_downstream_release_or_packaging_job(name, cfg)
    }

    for job_name, job_cfg in downstream_jobs.items():
        needs = set(_normalize_needs(job_cfg.get("needs")))
        missing = [req for req in REQUIRED_QUARANTINE_JOBS if req not in needs]
        assert not missing, (
            f"Downstream job '{job_name}' is missing required needs entries: {missing} "
            f"(current needs={sorted(needs)!r})"
        )


def test_workflow_job_graph_has_no_cycles():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    cycles = _find_dependency_cycles(adjacency)
    assert not cycles, f"Circular job dependencies detected in {WORKFLOW_PATH}: {cycles}"


def test_workflow_needs_have_no_dangling_references():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    dangling = _find_dangling_needs(adjacency)
    assert not dangling, (
        f"Dangling job 'needs' references in {WORKFLOW_PATH}: {dangling}"
    )


@pytest.mark.parametrize(
    ("graph", "expect_cycle"),
    [
        ({"a": [], "b": ["a"], "c": ["a", "b"]}, False),
        ({"a": ["b"], "b": ["a"]}, True),
        ({"a": ["b"], "b": ["c"], "c": ["a"]}, True),
        ({"self-loop": ["self-loop"]}, True),
    ],
)
def test_find_dependency_cycles_detects_circular_graphs(graph: dict[str, list[str]], expect_cycle: bool):
    cycles = _find_dependency_cycles(graph)
    assert bool(cycles) is expect_cycle


@pytest.mark.parametrize(
    ("graph", "expected_dangling"),
    [
        ({"preflight-tools": [], "quarantine-master-tests": ["preflight-tools"]}, []),
        (
            {"preflight-tools": [], "quarantine-master-tests": ["preflight-tool"]},
            [("quarantine-master-tests", "preflight-tool")],
        ),
        (
            {"release": ["quarantine-bundle-tests", "missing-master"]},
            [("release", "missing-master")],
        ),
    ],
)
def test_find_dangling_needs_detects_typos(
    graph: dict[str, list[str]],
    expected_dangling: list[tuple[str, str]],
):
    assert _find_dangling_needs(graph) == expected_dangling


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"permissions": {"contents": "read"}, "jobs": {}}}, True),
        ({"__parsed__": {"permissions": {"contents": "write"}, "jobs": {}}}, False),
        ({"__parsed__": {"jobs": {}}}, False),
        ({"__raw_text__": "permissions:\n  contents: read\njobs:\n"}, True),
        ({"__raw_text__": "permissions:\n  contents: write\njobs:\n"}, False),
    ],
)
def test_assert_top_level_contents_read_permissions(doc: dict, should_pass: bool):
    if should_pass:
        _assert_top_level_contents_read_permissions(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_top_level_contents_read_permissions(doc)


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"jobs": {"job-a": {"permissions": {"contents": "read"}}}}}, True),
        ({"__parsed__": {"jobs": {"job-a": {"permissions": {"contents": "write"}}}}}, False),
        ({"__parsed__": {"jobs": {"job-a": {"permissions": "write-all"}}}}, False),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions:\n      contents: read\n"}, True),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions:\n      contents: write\n"}, False),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions: write-all\n"}, False),
    ],
)
def test_assert_no_job_elevates_contents_write(doc: dict, should_pass: bool):
    if should_pass:
        _assert_no_job_elevates_contents_write(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_no_job_elevates_contents_write(doc)
permissions.contentsadpbetty-ci.ymlfrom pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_document(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        if not isinstance(data, dict):
            raise AssertionError("Workflow must parse to a top-level mapping")
        jobs = data.get("jobs")
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return {"__parsed__": data, "__raw_text__": text}
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _load_workflow_jobs(path: Path) -> dict:
    doc = _load_workflow_document(path)
    if "__parsed__" in doc:
        return doc["__parsed__"]["jobs"]
    return {"__raw_text__": doc["__raw_text__"]}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _assert_top_level_contents_read_permissions(doc: dict) -> None:
    if "__parsed__" in doc:
        perms = doc["__parsed__"].get("permissions")
        assert isinstance(perms, dict), (
            f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions' mapping"
        )
        contents_perm = perms.get("contents")
        assert contents_perm == "read", (
            f"Workflow {WORKFLOW_PATH} must declare top-level permissions.contents: read; "
            f"got {contents_perm!r}"
        )
        return

    raw = doc["__raw_text__"]
    block_match = re.search(
        r"^permissions:\s*\n((?:  [^\n]*\n?)*)",
        raw,
        flags=re.MULTILINE,
    )
    assert block_match, (
        f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions:' block"
    )
    block = block_match.group(1)
    assert re.search(r"^\s{2}contents:\s*read\s*$", block, flags=re.MULTILINE), (
        f"Workflow {WORKFLOW_PATH} must set top-level permissions.contents: read"
    )


def _assert_no_job_elevates_contents_write(doc: dict) -> None:
    if "__parsed__" in doc:
        jobs = doc["__parsed__"].get("jobs", {})
        assert isinstance(jobs, dict)
        for job_name, job_cfg in jobs.items():
            if not isinstance(job_cfg, dict):
                continue
            perms = job_cfg.get("permissions")
            if isinstance(perms, str):
                assert perms not in {"write", "write-all"}, (
                    f"Job '{job_name}' must not elevate permissions to '{perms}'"
                )
            elif isinstance(perms, dict):
                contents_perm = perms.get("contents")
                assert contents_perm != "write", (
                    f"Job '{job_name}' must not override permissions.contents to 'write'"
                )
        return

    raw = doc["__raw_text__"]
    jobs_match = re.search(r"^jobs:\s*\n(.*)", raw, flags=re.MULTILINE | re.DOTALL)
    assert jobs_match, "Workflow missing top-level 'jobs:' section"
    jobs_section = jobs_match.group(1)

    for match in re.finditer(
        r"^  ([A-Za-z0-9_-]+):\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
        jobs_section,
        flags=re.MULTILINE | re.DOTALL,
    ):
        job_name = match.group(1)
        block = match.group(2)
        if re.search(r"^\s{4}permissions:\s*(write|write-all)\s*$", block, flags=re.MULTILINE):
            raise AssertionError(f"Job '{job_name}' must not elevate permissions to write")
        perm_block = re.search(
            r"^\s{4}permissions:\s*\n((?:\s{6,}[^\n]*\n?)*)",
            block,
            flags=re.MULTILINE,
        )
        if perm_block and re.search(r"^\s{6,}contents:\s*write\s*$", perm_block.group(1), flags=re.MULTILINE):
            raise AssertionError(
                f"Job '{job_name}' must not override permissions.contents to 'write'"
            )


def _find_dependency_cycles(adjacency: dict[str, list[str]]) -> list[list[str]]:
    """Detect cycles in a job -> needs adjacency map using 3-color DFS."""
    state: dict[str, int] = {}
    stack: list[str] = []
    cycles: list[list[str]] = []

    def dfs(node: str) -> None:
        state[node] = 1
        stack.append(node)
        for dep in adjacency.get(node, []):
            dep_state = state.get(dep, 0)
            if dep_state == 1:
                cycle_start = stack.index(dep)
                cycles.append([*stack[cycle_start:], dep])
            elif dep_state == 0:
                dfs(dep)
        stack.pop()
        state[node] = 2

    for job_name in adjacency:
        if state.get(job_name, 0) == 0:
            dfs(job_name)

    return cycles


def _find_dangling_needs(adjacency: dict[str, list[str]]) -> list[tuple[str, str]]:
    """Return (job_name, missing_dep) pairs for any needs entry not in jobs."""
    defined_jobs = set(adjacency.keys())
    dangling: list[tuple[str, str]] = []
    for job_name, deps in adjacency.items():
        for dep in deps:
            if dep not in defined_jobs:
                dangling.append((job_name, dep))
    return dangling


def _extract_raw_needs_adjacency(raw: str) -> dict[str, list[str]]:
    adjacency: dict[str, list[str]] = {}
    current_job: str | None = None
    in_needs_block = False

    for line in raw.splitlines():
        job_match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
        if job_match:
            current_job = job_match.group(1)
            adjacency.setdefault(current_job, [])
            in_needs_block = False
            continue
        if current_job is None:
            continue

        inline_match = re.match(r"^\s{4}needs:\s*\[([^\]]*)\]\s*$", line)
        if inline_match:
            items = [x.strip().strip("'\"") for x in inline_match.group(1).split(",") if x.strip()]
            adjacency[current_job].extend(items)
            in_needs_block = False
            continue

        scalar_match = re.match(r"^\s{4}needs:\s*([A-Za-z0-9_-]+)\s*$", line)
        if scalar_match:
            adjacency[current_job].append(scalar_match.group(1))
            in_needs_block = False
            continue

        if re.match(r"^\s{4}needs:\s*$", line):
            in_needs_block = True
            continue

        if in_needs_block:
            list_match = re.match(r"^\s{6}-\s*([A-Za-z0-9_-]+)\s*$", line)
            if list_match:
                adjacency[current_job].append(list_match.group(1))
            elif not re.match(r"^\s{6,}", line):
                in_needs_block = False

    return adjacency


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = _normalize_needs(job.get("needs"))
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def _is_downstream_release_or_packaging_job(job_name: str, job_cfg: dict) -> bool:
    if job_name in REQUIRED_QUARANTINE_JOBS or job_name == "preflight-tools":
        return False

    name_lower = job_name.lower()
    if any(token in name_lower for token in DOWNSTREAM_GATE_TOKENS):
        return True

    needs = set(_normalize_needs(job_cfg.get("needs")))
    return bool(needs & set(REQUIRED_QUARANTINE_JOBS))


def test_workflow_declares_top_level_readonly_contents_permissions():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_top_level_contents_read_permissions(doc)


def test_no_job_elevates_contents_permissions_to_write():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_no_job_elevates_contents_write(doc)


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )


def test_downstream_release_and_packaging_jobs_wait_on_both_quarantine_suites():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        for line in raw.splitlines():
            match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
            if not match:
                continue
            job_name = match.group(1)
            if any(token in job_name.lower() for token in DOWNSTREAM_GATE_TOKENS):
                block_match = re.search(
                    rf"^  {re.escape(job_name)}:\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
                    raw,
                    flags=re.MULTILINE | re.DOTALL,
                )
                block = block_match.group(1) if block_match else ""
                for req in REQUIRED_QUARANTINE_JOBS:
                    assert req in block, (
                        f"Downstream job '{job_name}' must list '{req}' in needs"
                    )
        return

    downstream_jobs = {
        name: cfg
        for name, cfg in jobs.items()
        if isinstance(cfg, dict) and _is_downstream_release_or_packaging_job(name, cfg)
    }

    for job_name, job_cfg in downstream_jobs.items():
        needs = set(_normalize_needs(job_cfg.get("needs")))
        missing = [req for req in REQUIRED_QUARANTINE_JOBS if req not in needs]
        assert not missing, (
            f"Downstream job '{job_name}' is missing required needs entries: {missing} "
            f"(current needs={sorted(needs)!r})"
        )


def test_workflow_job_graph_has_no_cycles():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    cycles = _find_dependency_cycles(adjacency)
    assert not cycles, f"Circular job dependencies detected in {WORKFLOW_PATH}: {cycles}"


def test_workflow_needs_have_no_dangling_references():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    dangling = _find_dangling_needs(adjacency)
    assert not dangling, (
        f"Dangling job 'needs' references in {WORKFLOW_PATH}: {dangling}"
    )


@pytest.mark.parametrize(
    ("graph", "expect_cycle"),
    [
        ({"a": [], "b": ["a"], "c": ["a", "b"]}, False),
        ({"a": ["b"], "b": ["a"]}, True),
        ({"a": ["b"], "b": ["c"], "c": ["a"]}, True),
        ({"self-loop": ["self-loop"]}, True),
    ],
)
def test_find_dependency_cycles_detects_circular_graphs(graph: dict[str, list[str]], expect_cycle: bool):
    cycles = _find_dependency_cycles(graph)
    assert bool(cycles) is expect_cycle


@pytest.mark.parametrize(
    ("graph", "expected_dangling"),
    [
        ({"preflight-tools": [], "quarantine-master-tests": ["preflight-tools"]}, []),
        (
            {"preflight-tools": [], "quarantine-master-tests": ["preflight-tool"]},
            [("quarantine-master-tests", "preflight-tool")],
        ),
        (
            {"release": ["quarantine-bundle-tests", "missing-master"]},
            [("release", "missing-master")],
        ),
    ],
)
def test_find_dangling_needs_detects_typos(
    graph: dict[str, list[str]],
    expected_dangling: list[tuple[str, str]],
):
    assert _find_dangling_needs(graph) == expected_dangling


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"permissions": {"contents": "read"}, "jobs": {}}}, True),
        ({"__parsed__": {"permissions": {"contents": "write"}, "jobs": {}}}, False),
        ({"__parsed__": {"jobs": {}}}, False),
        ({"__raw_text__": "permissions:\n  contents: read\njobs:\n"}, True),
        ({"__raw_text__": "permissions:\n  contents: write\njobs:\n"}, False),
    ],
)
def test_assert_top_level_contents_read_permissions(doc: dict, should_pass: bool):
    if should_pass:
        _assert_top_level_contents_read_permissions(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_top_level_contents_read_permissions(doc)


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"jobs": {"job-a": {"permissions": {"contents": "read"}}}}}, True),
        ({"__parsed__": {"jobs": {"job-a": {"permissions": {"contents": "write"}}}}}, False),
        ({"__parsed__": {"jobs": {"job-a": {"permissions": "write-all"}}}}, False),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions:\n      contents: read\n"}, True),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions:\n      contents: write\n"}, False),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions: write-all\n"}, False),
    ],
)
def test_assert_no_job_elevates_contents_write(doc: dict, should_pass: bool):
    if should_pass:
        _assert_no_job_elevates_contents_write(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_no_job_elevates_contents_write(doc)
Everything legal safe and secure and clean and honest and fair and lawful and safe for everyone 
Add a test in tests/test_workflow_ordering.py ensuring no job in adpbetty-ci.yml overrides permissions.contents to write.
from pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_document(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        if not isinstance(data, dict):
            raise AssertionError("Workflow must parse to a top-level mapping")
        jobs = data.get("jobs")
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return {"__parsed__": data, "__raw_text__": text}
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _load_workflow_jobs(path: Path) -> dict:
    doc = _load_workflow_document(path)
    if "__parsed__" in doc:
        return doc["__parsed__"]["jobs"]
    return {"__raw_text__": doc["__raw_text__"]}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _assert_top_level_contents_read_permissions(doc: dict) -> None:
    if "__parsed__" in doc:
        perms = doc["__parsed__"].get("permissions")
        assert isinstance(perms, dict), (
            f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions' mapping"
        )
        contents_perm = perms.get("contents")
        assert contents_perm == "read", (
            f"Workflow {WORKFLOW_PATH} must declare top-level permissions.contents: read; "
            f"got {contents_perm!r}"
        )
        return

    raw = doc["__raw_text__"]
    block_match = re.search(
        r"^permissions:\s*\n((?:  [^\n]*\n?)*)",
        raw,
        flags=re.MULTILINE,
    )
    assert block_match, (
        f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions:' block"
    )
    block = block_match.group(1)
    assert re.search(r"^\s{2}contents:\s*read\s*$", block, flags=re.MULTILINE), (
        f"Workflow {WORKFLOW_PATH} must set top-level permissions.contents: read"
    )


def _assert_no_job_elevates_contents_write(doc: dict) -> None:
    if "__parsed__" in doc:
        jobs = doc["__parsed__"].get("jobs", {})
        assert isinstance(jobs, dict)
        for job_name, job_cfg in jobs.items():
            if not isinstance(job_cfg, dict):
                continue
            perms = job_cfg.get("permissions")
            if isinstance(perms, str):
                assert perms not in {"write", "write-all"}, (
                    f"Job '{job_name}' must not elevate permissions to '{perms}'"
                )
            elif isinstance(perms, dict):
                contents_perm = perms.get("contents")
                assert contents_perm != "write", (
                    f"Job '{job_name}' must not override permissions.contents to 'write'"
                )
        return

    raw = doc["__raw_text__"]
    jobs_match = re.search(r"^jobs:\s*\n(.*)", raw, flags=re.MULTILINE | re.DOTALL)
    assert jobs_match, "Workflow missing top-level 'jobs:' section"
    jobs_section = jobs_match.group(1)

    for match in re.finditer(r"^  ([A-Za-z0-9_-]+):\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)", jobs_section, flags=re.MULTILINE | re.DOTALL):
        job_name = match.group(1)
        block = match.group(2)
        if re.search(r"^\s{4}permissions:\s*(write|write-all)\s*$", block, flags=re.MULTILINE):
            raise AssertionError(f"Job '{job_name}' must not elevate permissions to write")
        perm_block = re.search(r"^\s{4}permissions:\s*\n((?:\s{6,}[^\n]*\n?)*)", block, flags=re.MULTILINE)
        if perm_block and re.search(r"^\s{6,}contents:\s*write\s*$", perm_block.group(1), flags=re.MULTILINE):
            raise AssertionError(
                f"Job '{job_name}' must not override permissions.contents to 'write'"
            )


def _find_dependency_cycles(adjacency: dict[str, list[str]]) -> list[list[str]]:
    """Detect cycles in a job -> needs adjacency map using 3-color DFS."""
    state: dict[str, int] = {}  # 0=unvisited, 1=visiting, 2=visited
    stack: list[str] = []
    cycles: list[list[str]] = []

    def dfs(node: str) -> None:
        state[node] = 1
        stack.append(node)
        for dep in adjacency.get(node, []):
            dep_state = state.get(dep, 0)
            if dep_state == 1:
                cycle_start = stack.index(dep)
                cycles.append([*stack[cycle_start:], dep])
            elif dep_state == 0:
                dfs(dep)
        stack.pop()
        state[node] = 2

    for job_name in adjacency:
        if state.get(job_name, 0) == 0:
            dfs(job_name)

    return cycles


def _find_dangling_needs(adjacency: dict[str, list[str]]) -> list[tuple[str, str]]:
    """Return (job_name, missing_dep) pairs for any needs entry not in jobs."""
    defined_jobs = set(adjacency.keys())
    dangling: list[tuple[str, str]] = []
    for job_name, deps in adjacency.items():
        for dep in deps:
            if dep not in defined_jobs:
                dangling.append((job_name, dep))
    return dangling


def _extract_raw_needs_adjacency(raw: str) -> dict[str, list[str]]:
    adjacency: dict[str, list[str]] = {}
    current_job: str | None = None
    in_needs_block = False

    for line in raw.splitlines():
        job_match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
        if job_match:
            current_job = job_match.group(1)
            adjacency.setdefault(current_job, [])
            in_needs_block = False
            continue
        if current_job is None:
            continue

        inline_match = re.match(r"^\s{4}needs:\s*\[([^\]]*)\]\s*$", line)
        if inline_match:
            items = [x.strip().strip("'\"") for x in inline_match.group(1).split(",") if x.strip()]
            adjacency[current_job].extend(items)
            in_needs_block = False
            continue

        scalar_match = re.match(r"^\s{4}needs:\s*([A-Za-z0-9_-]+)\s*$", line)
        if scalar_match:
            adjacency[current_job].append(scalar_match.group(1))
            in_needs_block = False
            continue

        if re.match(r"^\s{4}needs:\s*$", line):
            in_needs_block = True
            continue

        if in_needs_block:
            list_match = re.match(r"^\s{6}-\s*([A-Za-z0-9_-]+)\s*$", line)
            if list_match:
                adjacency[current_job].append(list_match.group(1))
            elif not re.match(r"^\s{6,}", line):
                in_needs_block = False

    return adjacency


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = _normalize_needs(job.get("needs"))
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def _is_downstream_release_or_packaging_job(job_name: str, job_cfg: dict) -> bool:
    if job_name in REQUIRED_QUARANTINE_JOBS or job_name == "preflight-tools":
        return False

    name_lower = job_name.lower()
    if any(token in name_lower for token in DOWNSTREAM_GATE_TOKENS):
        return True

    needs = set(_normalize_needs(job_cfg.get("needs")))
    return bool(needs & set(REQUIRED_QUARANTINE_JOBS))


def test_workflow_declares_top_level_readonly_contents_permissions():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_top_level_contents_read_permissions(doc)


def test_no_job_elevates_contents_permissions_to_write():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_no_job_elevates_contents_write(doc)


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )


def test_downstream_release_and_packaging_jobs_wait_on_both_quarantine_suites():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        for line in raw.splitlines():
            match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
            if not match:
                continue
            job_name = match.group(1)
            if any(token in job_name.lower() for token in DOWNSTREAM_GATE_TOKENS):
                block_match = re.search(
                    rf"^  {re.escape(job_name)}:\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
                    raw,
                    flags=re.MULTILINE | re.DOTALL,
                )
                block = block_match.group(1) if block_match else ""
                for req in REQUIRED_QUARANTINE_JOBS:
                    assert req in block, (
                        f"Downstream job '{job_name}' must list '{req}' in needs"
                    )
        return

    downstream_jobs = {
        name: cfg
        for name, cfg in jobs.items()
        if isinstance(cfg, dict) and _is_downstream_release_or_packaging_job(name, cfg)
    }

    for job_name, job_cfg in downstream_jobs.items():
        needs = set(_normalize_needs(job_cfg.get("needs")))
        missing = [req for req in REQUIRED_QUARANTINE_JOBS if req not in needs]
        assert not missing, (
            f"Downstream job '{job_name}' is missing required needs entries: {missing} "
            f"(current needs={sorted(needs)!r})"
        )


def test_workflow_job_graph_has_no_cycles():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    cycles = _find_dependency_cycles(adjacency)
    assert not cycles, f"Circular job dependencies detected in {WORKFLOW_PATH}: {cycles}"


def test_workflow_needs_have_no_dangling_references():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    dangling = _find_dangling_needs(adjacency)
    assert not dangling, (
        f"Dangling job 'needs' references in {WORKFLOW_PATH}: {dangling}"
    )


@pytest.mark.parametrize(
    ("graph", "expect_cycle"),
    [
        ({"a": [], "b": ["a"], "c": ["a", "b"]}, False),
        ({"a": ["b"], "b": ["a"]}, True),
        ({"a": ["b"], "b": ["c"], "c": ["a"]}, True),
        ({"self-loop": ["self-loop"]}, True),
    ],
)
def test_find_dependency_cycles_detects_circular_graphs(graph: dict[str, list[str]], expect_cycle: bool):
    cycles = _find_dependency_cycles(graph)
    assert bool(cycles) is expect_cycle


@pytest.mark.parametrize(
    ("graph", "expected_dangling"),
    [
        ({"preflight-tools": [], "quarantine-master-tests": ["preflight-tools"]}, []),
        (
            {"preflight-tools": [], "quarantine-master-tests": ["preflight-tool"]},
            [("quarantine-master-tests", "preflight-tool")],
        ),
        (
            {"release": ["quarantine-bundle-tests", "missing-master"]},
            [("release", "missing-master")],
        ),
    ],
)
def test_find_dangling_needs_detects_typos(
    graph: dict[str, list[str]],
    expected_dangling: list[tuple[str, str]],
):
    assert _find_dangling_needs(graph) == expected_dangling


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"permissions": {"contents": "read"}, "jobs": {}}}, True),
        ({"__parsed__": {"permissions": {"contents": "write"}, "jobs": {}}}, False),
        ({"__parsed__": {"jobs": {}}}, False),
        ({"__raw_text__": "permissions:\n  contents: read\njobs:\n"}, True),
        ({"__raw_text__": "permissions:\n  contents: write\njobs:\n"}, False),
    ],
)
def test_assert_top_level_contents_read_permissions(doc: dict, should_pass: bool):
    if should_pass:
        _assert_top_level_contents_read_permissions(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_top_level_contents_read_permissions(doc)


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"jobs": {"job-a": {"permissions": {"contents": "read"}}}}}, True),
        ({"__parsed__": {"jobs": {"job-a": {"permissions": {"contents": "write"}}}}}, False),
        ({"__parsed__": {"jobs": {"job-a": {"permissions": "write-all"}}}}, False),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions:\n      contents: read\n"}, True),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions:\n      contents: write\n"}, False),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions: write-all\n"}, False),
    ],
)
def test_assert_no_job_elevates_contents_write(doc: dict, should_pass: bool):
    if should_pass:
        _assert_no_job_elevates_contents_write(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_no_job_elevates_contents_write(doc)
from pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_document(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        if not isinstance(data, dict):
            raise AssertionError("Workflow must parse to a top-level mapping")
        jobs = data.get("jobs")
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return {"__parsed__": data, "__raw_text__": text}
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _load_workflow_jobs(path: Path) -> dict:
    doc = _load_workflow_document(path)
    if "__parsed__" in doc:
        return doc["__parsed__"]["jobs"]
    return {"__raw_text__": doc["__raw_text__"]}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _assert_top_level_contents_read_permissions(doc: dict) -> None:
    if "__parsed__" in doc:
        perms = doc["__parsed__"].get("permissions")
        assert isinstance(perms, dict), (
            f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions' mapping"
        )
        contents_perm = perms.get("contents")
        assert contents_perm == "read", (
            f"Workflow {WORKFLOW_PATH} must declare top-level permissions.contents: read; "
            f"got {contents_perm!r}"
        )
        return

    raw = doc["__raw_text__"]
    block_match = re.search(
        r"^permissions:\s*\n((?:  [^\n]*\n?)*)",
        raw,
        flags=re.MULTILINE,
    )
    assert block_match, (
        f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions:' block"
    )
    block = block_match.group(1)
    assert re.search(r"^\s{2}contents:\s*read\s*$", block, flags=re.MULTILINE), (
        f"Workflow {WORKFLOW_PATH} must set top-level permissions.contents: read"
    )


def _assert_no_job_elevates_contents_write(doc: dict) -> None:
    if "__parsed__" in doc:
        jobs = doc["__parsed__"].get("jobs", {})
        assert isinstance(jobs, dict)
        for job_name, job_cfg in jobs.items():
            if not isinstance(job_cfg, dict):
                continue
            perms = job_cfg.get("permissions")
            if isinstance(perms, str):
                assert perms not in {"write", "write-all"}, (
                    f"Job '{job_name}' must not elevate permissions to '{perms}'"
                )
            elif isinstance(perms, dict):
                contents_perm = perms.get("contents")
                assert contents_perm != "write", (
                    f"Job '{job_name}' must not override permissions.contents to 'write'"
                )
        return

    raw = doc["__raw_text__"]
    jobs_match = re.search(r"^jobs:\s*\n(.*)", raw, flags=re.MULTILINE | re.DOTALL)
    assert jobs_match, "Workflow missinnofrom pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_document(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        if not isinstance(data, dict):
            raise AssertionError("Workflow must parse to a top-level mapping")
        jobs = data.get("jobs")
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return {"__parsed__": data, "__raw_text__": text}
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _load_workflow_jobs(path: Path) -> dict:
    doc = _load_workflow_document(path)
    if "__parsed__" in doc:
        return doc["__parsed__"]["jobs"]
    return {"__raw_text__": doc["__raw_text__"]}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _assert_top_level_contents_read_permissions(doc: dict) -> None:
    if "__parsed__" in doc:
        perms = doc["__parsed__"].get("permissions")
        assert isinstance(perms, dict), (
            f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions' mapping"
        )
        contents_perm = perms.get("contents")
        assert contents_perm == "read", (
            f"Workflow {WORKFLOW_PATH} must declare top-level permissions.contents: read; "
            f"got {contents_perm!r}"
        )
        return

    raw = doc["__raw_text__"]
    block_match = re.search(
        r"^permissions:\s*\n((?:  [^\n]*\n?)*)",
        raw,
        flags=re.MULTILINE,
    )
    assert block_match, (
        f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions:' block"
    )
    block = block_match.group(1)
    assert re.search(r"^\s{2}contents:\s*read\s*$", block, flags=re.MULTILINE), (
        f"Workflow {WORKFLOW_PATH} must set top-level permissions.contents: read"
    )


def _assert_no_job_elevates_contents_write(doc: dict) -> None:
    if "__parsed__" in doc:
        jobs = doc["__parsed__"].get("jobs", {})
        assert isinstance(jobs, dict)
        for job_name, job_cfg in jobs.items():
            if not isinstance(job_cfg, dict):
                continue
            perms = job_cfg.get("permissions")
            if isinstance(perms, str):
                assert perms not in {"write", "write-all"}, (
                    f"Job '{job_name}' must not elevate permissions to '{perms}'"
                )
            elif isinstance(perms, dict):
                contents_perm = perms.get("contents")
                assert contents_perm != "write", (
                    f"Job '{job_name}' must not override permissions.contents to 'write'"
                )
        return

    raw = doc["__raw_text__"]
    jobs_match = re.search(r"^jobs:\s*\n(.*)", raw, flags=re.MULTILINE | re.DOTALL)
    assert jobs_match, "Workflow missing top-level 'jobs:' section"
    jobs_section = jobs_match.group(1)

    for match in re.finditer(r"^  ([A-Za-z0-9_-]+):\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)", jobs_section, flags=re.MULTILINE | re.DOTALL):
        job_name = match.group(1)
        block = match.group(2)
        if re.search(r"^\s{4}permissions:\s*(write|write-all)\s*$", block, flags=re.MULTILINE):
            raise AssertionError(f"Job '{job_name}' must not elevate permissions to write")
        perm_block = re.search(r"^\s{4}permissions:\s*\n((?:\s{6,}[^\n]*\n?)*)", block, flags=re.MULTILINE)
        if perm_block and re.search(r"^\s{6,}contents:\s*write\s*$", perm_block.group(1), flags=re.MULTILINE):
            raise AssertionError(
                f"Job '{job_name}' must not override permissions.contents to 'write'"
            )


def _find_dependency_cycles(adjacency: dict[str, list[str]]) -> list[list[str]]:
    """Detect cycles in a job -> needs adjacency map using 3-color DFS."""
    state: dict[str, int] = {}  # 0=unvisited, 1=visiting, 2=visited
    stack: list[str] = []
    cycles: list[list[str]] = []

    def dfs(node: str) -> None:
        state[node] = 1
        stack.append(node)
        for dep in adjacency.get(node, []):
            dep_state = state.get(dep, 0)
            if dep_state == 1:
                cycle_start = stack.index(dep)
                cycles.append([*stack[cycle_start:], dep])
            elif dep_state == 0:
                dfs(dep)
        stack.pop()
        state[node] = 2

    for job_name in adjacency:
        if state.get(job_name, 0) == 0:
            dfs(job_name)

    return cycles


def _find_dangling_needs(adjacency: dict[str, list[str]]) -> list[tuple[str, str]]:
    """Return (job_name, missing_dep) pairs for any needs entry not in jobs."""
    defined_jobs = set(adjacency.keys())
    dangling: list[tuple[str, str]] = []
    for job_name, deps in adjacency.items():
        for dep in deps:
            if dep not in defined_jobs:
                dangling.append((job_name, dep))
    return dangling


def _extract_raw_needs_adjacency(raw: str) -> dict[str, list[str]]:
    adjacency: dict[str, list[str]] = {}
    current_job: str | None = None
    in_needs_block = False

    for line in raw.splitlines():
        job_match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
        if job_match:
            current_job = job_match.group(1)
            adjacency.setdefault(current_job, [])
            in_needs_block = False
            continue
        if current_job is None:
            continue

        inline_match = re.match(r"^\s{4}needs:\s*\[([^\]]*)\]\s*$", line)
        if inline_match:
            items = [x.strip().strip("'\"") for x in inline_match.group(1).split(",") if x.strip()]
            adjacency[current_job].extend(items)
            in_needs_block = False
            continue

        scalar_match = re.match(r"^\s{4}needs:\s*([A-Za-z0-9_-]+)\s*$", line)
        if scalar_match:
            adjacency[current_job].append(scalar_match.group(1))
            in_needs_block = False
            continue

        if re.match(r"^\s{4}needs:\s*$", line):
            in_needs_block = True
            continue

        if in_needs_block:
            list_match = re.match(r"^\s{6}-\s*([A-Za-z0-9_-]+)\s*$", line)
            if list_match:
                adjacency[current_job].append(list_match.group(1))
            elif not re.match(r"^\s{6,}", line):
                in_needs_block = False

    return adjacency


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = _normalize_needs(job.get("needs"))
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def _is_downstream_release_or_packaging_job(job_name: str, job_cfg: dict) -> bool:
    if job_name in REQUIRED_QUARANTINE_JOBS or job_name == "preflight-tools":
        return False

    name_lower = job_name.lower()
    if any(token in name_lower for token in DOWNSTREAM_GATE_TOKENS):
        return True

    needs = set(_normalize_needs(job_cfg.get("needs")))
    return bool(needs & set(REQUIRED_QUARANTINE_JOBS))


def test_workflow_declares_top_level_readonly_contents_permissions():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_top_level_contents_read_permissions(doc)


def test_no_job_elevates_contents_permissions_to_write():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_no_job_elevates_contents_write(doc)


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )


def test_downstream_release_and_packaging_jobs_wait_on_both_quarantine_suites():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        for line in raw.splitlines():
            match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
            if not match:
                continue
            job_name = match.group(1)
            if any(token in job_name.lower() for token in DOWNSTREAM_GATE_TOKENS):
                block_match = re.search(
                    rf"^  {re.escape(job_name)}:\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
                    raw,
                    flags=re.MULTILINE | re.DOTALL,
                )
                block = block_match.group(1) if block_match else ""
                for req in REQUIRED_QUARANTINE_JOBS:
                    assert req in block, (
                        f"Downstream job '{job_name}' must list '{req}' in needs"
                    )
        return

    downstream_jobs = {
        name: cfg
        for name, cfg in jobs.items()
        if isinstance(cfg, dict) and _is_downstream_release_or_packaging_job(name, cfg)
    }

    for job_name, job_cfg in downstream_jobs.items():
        needs = set(_normalize_needs(job_cfg.get("needs")))
        missing = [req for req in REQUIRED_QUARANTINE_JOBS if req not in needs]
        assert not missing, (
            f"Downstream job '{job_name}' is missing required needs entries: {missing} "
            f"(current needs={sorted(needs)!r})"
        )


def test_workflow_job_graph_has_no_cycles():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    cycles = _find_dependency_cycles(adjacency)
    assert not cycles, f"Circular job dependencies detected in {WORKFLOW_PATH}: {cycles}"


def test_workflow_needs_have_no_dangling_references():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    dangling = _find_dangling_needs(adjacency)
    assert not dangling, (
        f"Dangling job 'needs' references in {WORKFLOW_PATH}: {dangling}"
    )


@pytest.mark.parametrize(
    ("graph", "expect_cycle"),
    [
        ({"a": [], "b": ["a"], "c": ["a", "b"]}, False),
        ({"a": ["b"], "b": ["a"]}, True),
        ({"a": ["b"], "b": ["c"], "c": ["a"]}, True),
        ({"self-loop": ["self-loop"]}, True),
    ],
)
def test_find_dependency_cycles_detects_circular_graphs(graph: dict[str, list[str]], expect_cycle: bool):
    cycles = _find_dependency_cycles(graph)
    assert bool(cycles) is expect_cycle


@pytest.mark.parametrize(
    ("graph", "expected_dangling"),
    [
        ({"preflight-tools": [], "quarantine-master-tests": ["preflight-tools"]}, []),
        (
            {"preflight-tools": [], "quarantine-master-tests": ["preflight-tool"]},
            [("quarantine-master-tests", "preflight-tool")],
        ),
        (
            {"release": ["quarantine-bundle-tests", "missing-master"]},
            [("release", "missing-master")],
        ),
    ],
)
def test_find_dangling_needs_detects_typos(
    graph: dict[str, list[str]],
    expected_dangling: list[tuple[str, str]],
):
    assert _find_dangling_needs(graph) == expected_dangling


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"permissions": {"contents": "read"}, "jobs": {}}}, True),
        ({"__parsed__": {"permissions": {"contents": "write"}, "jobs": {}}}, False),
        ({"__parsed__": {"jobs": {}}}, False),
        ({"__raw_text__": "permissions:\n  contents: read\njobs:\n"}, True),
        ({"__raw_text__": "permissions:\n  contents: write\njobs:\n"}, False),
    ],
)
def test_assert_top_level_contents_read_permissions(doc: dict, should_pass: bool):
    if should_pass:
        _assert_top_level_contents_read_permissions(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_top_level_contents_read_permissions(doc)


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"jobs": {"job-a": {"permissions": {"contents": "read"}}}}}, True),
        ({"__parsed__": {"jobs": {"job-a": {"permissions": {"contents": "write"}}}}}, False),
        ({"__parsed__": {"jobs": {"job-a": {"permissions": "write-all"}}}}, False),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions:\n      contents: read\n"}, True),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions:\n      contents: write\n"}, False),
        ({"__raw_text__": "jobs:\n  job-a:\n    permissions: write-all\n"}, False),
    ],
)
def test_assert_no_job_elevates_contents_write(doc: dict, should_pass: bool):
    if should_pass:
        _assert_no_job_elevates_contents_write(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_no_job_elevates_contents_write(doc)
#!/usr/bin/env python3
"""Generate an offline SHA-256 manifest for voice, video, and work captures."""

from __future__ import annotations

import argparse
import hashlib
import json
from datetime import datetime, timezone
from pathlib import Path

MEDIA_EXTS = {
    ".wav", ".flac", ".ogg", ".opus", ".m4a", ".mp3",
    ".mp4", ".mkv", ".webm", ".mov",
    ".py", ".go", ".json", ".jsonl", ".md", ".patch", ".diff",
}


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(1024 * 1024), b""):
            h.update(chunk)
    return h.hexdigest()


def main() -> None:
    parser = argparse.ArgumentParser(description="Hash local voice/video/work captures offline")
    parser.add_argument("--capture-dir", type=Path, required=True)
    parser.add_argument("--out-manifest", type=Path, required=True)
    parser.add_argument("--include-all", action="store_true")
    args = parser.parse_args()

    items = []
    for p in sorted(args.capture_dir.rglob("*")):
        if not p.is_file() or p.is_symlink():
            continue
        if not args.include_all and p.suffix.lower() not in MEDIA_EXTS:
            continue
        stat = p.stat()
        items.append({
            "rel_path": str(p.relative_to(args.capture_dir)),
            "size_bytes": stat.st_size,
            "mtime_utc": datetime.fromtimestamp(stat.st_mtime, tz=timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
            "sha256": sha256_file(p),
        })

    payload = {
        "generated_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "capture_dir": str(args.capture_dir),
        "file_count": len(items),
        "items": items,
    }
    args.out_manifest.parent.mkdir(parents=True, exist_ok=True)
    args.out_manifest.write_text(json.dumps(payload, indent=2, sort_keys=True) + "\n", encoding="utf-8")


if __name__ == "__main__":
    main()
Add a test in tests/test_workflow_ordering.py ensuring no job in adpbetty-ci.yml overrides permissions.contents to write.from pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_document(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        if not isinstance(data, dict):
            raise AssertionError("Workflow must parse to a top-level mapping")
        jobs = data.get("jobs")
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return {"__parsed__": data, "__raw_text__": text}
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _load_workflow_jobs(path: Path) -> dict:
    doc = _load_workflow_document(path)
    if "__parsed__" in doc:
        return doc["__parsed__"]["jobs"]
    return {"__raw_text__": doc["__raw_text__"]}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _assert_top_level_contents_read_permissions(doc: dict) -> None:
    if "__parsed__" in doc:
        perms = doc["__parsed__"].get("permissions")
        assert isinstance(perms, dict), (
            f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions' mapping"
        )
        contents_perm = perms.get("contents")
        assert contents_perm == "read", (
            f"Workflow {WORKFLOW_PATH} must declare top-level permissions.contents: read; "
            f"got {contents_perm!r}"
        )
        return

    raw = doc["__raw_text__"]
    block_match = re.search(
        r"^permissions:\s*\n((?:  [^\n]*\n?)*)",
        raw,
        flags=re.MULTILINE,
    )
    assert block_match, (
        f"Workflow {WORKFLOW_PATH} must declare a top-level 'permissions:' block"
    )
    block = block_match.group(1)
    assert re.search(r"^\s{2}contents:\s*read\s*$", block, flags=re.MULTILINE), (
        f"Workflow {WORKFLOW_PATH} must set top-level permissions.contents: read"
    )


def _find_dependency_cycles(adjacency: dict[str, list[str]]) -> list[list[str]]:
    """Detect cycles in a job -> needs adjacency map using 3-color DFS."""
    state: dict[str, int] = {}  # 0=unvisited, 1=visiting, 2=visited
    stack: list[str] = []
    cycles: list[list[str]] = []

    def dfs(node: str) -> None:
        state[node] = 1
        stack.append(node)
        for dep in adjacency.get(node, []):
            dep_state = state.get(dep, 0)
            if dep_state == 1:
                cycle_start = stack.index(dep)
                cycles.append([*stack[cycle_start:], dep])
            elif dep_state == 0:
                dfs(dep)
        stack.pop()
        state[node] = 2

    for job_name in adjacency:
        if state.get(job_name, 0) == 0:
            dfs(job_name)

    return cycles


def _find_dangling_needs(adjacency: dict[str, list[str]]) -> list[tuple[str, str]]:
    """Return (job_name, missing_dep) pairs for any needs entry not in jobs."""
    defined_jobs = set(adjacency.keys())
    dangling: list[tuple[str, str]] = []
    for job_name, deps in adjacency.items():
        for dep in deps:
            if dep not in defined_jobs:
                dangling.append((job_name, dep))
    return dangling


def _extract_raw_needs_adjacency(raw: str) -> dict[str, list[str]]:
    adjacency: dict[str, list[str]] = {}
    current_job: str | None = None
    in_needs_block = False

    for line in raw.splitlines():
        job_match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
        if job_match:
            current_job = job_match.group(1)
            adjacency.setdefault(current_job, [])
            in_needs_block = False
            continue
        if current_job is None:
            continue

        inline_match = re.match(r"^\s{4}needs:\s*\[([^\]]*)\]\s*$", line)
        if inline_match:
            items = [x.strip().strip("'\"") for x in inline_match.group(1).split(",") if x.strip()]
            adjacency[current_job].extend(items)
            in_needs_block = False
            continue

        scalar_match = re.match(r"^\s{4}needs:\s*([A-Za-z0-9_-]+)\s*$", line)
        if scalar_match:
            adjacency[current_job].append(scalar_match.group(1))
            in_needs_block = False
            continue

        if re.match(r"^\s{4}needs:\s*$", line):
            in_needs_block = True
            continue

        if in_needs_block:
            list_match = re.match(r"^\s{6}-\s*([A-Za-z0-9_-]+)\s*$", line)
            if list_match:
                adjacency[current_job].append(list_match.group(1))
            elif not re.match(r"^\s{6,}", line):
                in_needs_block = False

    return adjacency


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = _normalize_needs(job.get("needs"))
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def _is_downstream_release_or_packaging_job(job_name: str, job_cfg: dict) -> bool:
    if job_name in REQUIRED_QUARANTINE_JOBS or job_name == "preflight-tools":
        return False

    name_lower = job_name.lower()
    if any(token in name_lower for token in DOWNSTREAM_GATE_TOKENS):
        return True

    needs = set(_normalize_needs(job_cfg.get("needs")))
    return bool(needs & set(REQUIRED_QUARANTINE_JOBS))


def test_workflow_declares_top_level_readonly_contents_permissions():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    doc = _load_workflow_document(WORKFLOW_PATH)
    _assert_top_level_contents_read_permissions(doc)


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )


def test_downstream_release_and_packaging_jobs_wait_on_both_quarantine_suites():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        for line in raw.splitlines():
            match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
            if not match:
                continue
            job_name = match.group(1)
            if any(token in job_name.lower() for token in DOWNSTREAM_GATE_TOKENS):
                block_match = re.search(
                    rf"^  {re.escape(job_name)}:\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
                    raw,
                    flags=re.MULTILINE | re.DOTALL,
                )
                block = block_match.group(1) if block_match else ""
                for req in REQUIRED_QUARANTINE_JOBS:
                    assert req in block, (
                        f"Downstream job '{job_name}' must list '{req}' in needs"
                    )
        return

    downstream_jobs = {
        name: cfg
        for name, cfg in jobs.items()
        if isinstance(cfg, dict) and _is_downstream_release_or_packaging_job(name, cfg)
    }

    for job_name, job_cfg in downstream_jobs.items():
        needs = set(_normalize_needs(job_cfg.get("needs")))
        missing = [req for req in REQUIRED_QUARANTINE_JOBS if req not in needs]
        assert not missing, (
            f"Downstream job '{job_name}' is missing required needs entries: {missing} "
            f"(current needs={sorted(needs)!r})"
        )


def test_workflow_job_graph_has_no_cycles():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    cycles = _find_dependency_cycles(adjacency)
    assert not cycles, f"Circular job dependencies detected in {WORKFLOW_PATH}: {cycles}"


def test_workflow_needs_have_no_dangling_references():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    dangling = _find_dangling_needs(adjacency)
    assert not dangling, (
        f"Dangling job 'needs' references in {WORKFLOW_PATH}: {dangling}"
    )


@pytest.mark.parametrize(
    ("graph", "expect_cycle"),
    [
        ({"a": [], "b": ["a"], "c": ["a", "b"]}, False),
        ({"a": ["b"], "b": ["a"]}, True),
        ({"a": ["b"], "b": ["c"], "c": ["a"]}, True),
        ({"self-loop": ["self-loop"]}, True),
    ],
)
def test_find_dependency_cycles_detects_circular_graphs(graph: dict[str, list[str]], expect_cycle: bool):
    cycles = _find_dependency_cycles(graph)
    assert bool(cycles) is expect_cycle


@pytest.mark.parametrize(
    ("graph", "expected_dangling"),
    [
        ({"preflight-tools": [], "quarantine-master-tests": ["preflight-tools"]}, []),
        (
            {"preflight-tools": [], "quarantine-master-tests": ["preflight-tool"]},
            [("quarantine-master-tests", "preflight-tool")],
        ),
        (
            {"release": ["quarantine-bundle-tests", "missing-master"]},
            [("release", "missing-master")],
        ),
    ],
)
def test_find_dangling_needs_detects_typos(
    graph: dict[str, list[str]],
    expected_dangling: list[tuple[str, str]],
):
    assert _find_dangling_needs(graph) == expected_dangling


@pytest.mark.parametrize(
    ("doc", "should_pass"),
    [
        ({"__parsed__": {"permissions": {"contents": "read"}, "jobs": {}}}, True),
        ({"__parsed__": {"permissions": {"contents": "write"}, "jobs": {}}}, False),
        ({"__parsed__": {"jobs": {}}}, False),
        ({"__raw_text__": "permissions:\n  contents: read\njobs:\n"}, True),
        ({"__raw_text__": "permissions:\n  contents: write\njobs:\n"}, False),
    ],
)
def test_assert_top_level_contents_read_permissions(doc: dict, should_pass: bool):
    if should_pass:
        _assert_top_level_contents_read_permissions(doc)
    else:
        with pytest.raises(AssertionError):
            _assert_top_level_contents_read_permissions(doc)
10Path.isPath.is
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
## /etc/audit/rules.d/99-adpbetty-vault.rules
## Clear existing rules and set a conservative buffer for offline stability
-D
-b 8192
-f 1

## 1. Protect the One-Way Vault & Ledger
-w /var/lib/adpbetty-vault/ -p wa -k adpbetty_vault_write
-w /var/lib/adpbetty-vault/LEDGER.jsonl -p wa -k adpbetty_ledger_tamper
-w /var/lib/adpbetty-vault/LEDGER.sha256 -p wa -k adpbetty_sidecar_tamper

## 2. Protect Sealing Code, Configs & Systemd Units
-w /etc/audit/rules.d/99-adpbetty-vault.rules -p wa -k adpbetty_audit_config
-w /etc/systemd/system/adpbetty-seal.service -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-seal.timer -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-heartbeat.service -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-heartbeat.timer -p wa -k adpbetty_systemd_tamper

## 3. Catch Attribute Stripping (chattr -a / -i) & Permission Changes
-a always,exit -F arch=b64 -S chmod,fchmod,fchmodat -F dir=/var/lib/adpbetty-vault -k adpbetty_perm_change
-a always,exit -F arch=b64 -S chown,fchown,fchownat -F dir=/var/lib/adpbetty-vault -k adpbetty_owner_change
-a always,exit -F arch=b64 -S ioctl -F a1=0x40046602 -k adpbetty_chattr_modify

## 4. Offline Physical / USB & Media Mounts
-w /media/ -p wa -k adpbetty_removable_media
-w /mnt/ -p wa -k adpbetty_removable_media
-a always,exit -F arch=b64 -S mount,umount2 -k adpbetty_mount_event

## 5. Privilege Escalation & Identity Files
-w /etc/passwd -p wa -k adpbetty_identity
-w /etc/shadow -p wa -k adpbetty_identity
-w /etc/sudoers -p wa -k adpbetty_sudoers
-w /etc/sudoers.d/ -p wa -k adpbetty_sudoers

## 6. Passive Local Canary (Optional — adjust path to your decoy file)
-w /var/lib/adpbetty-vault/.canary_credentials.env -p rwa -k adpbetty_canary_hit

## Make rules immutable until reboot (uncomment once verified)
#-e 2
sudo augenrules --load
sudo auditctl -l | grep adpbetty_
#!/usr/bin/env python3
"""Write a minimal offline health heartbeat for adpbetty-one-way-vault."""

import json
import os
import shutil
import time
from datetime import datetime, timezone
from pathlib import Path

VAULT_DIR = Path("/var/lib/adpbetty-vault")
HEARTBEAT_LOG = VAULT_DIR / "heartbeat.jsonl"
LEDGER_PATH = VAULT_DIR / "LEDGER.jsonl"
SIDECAR_PATH = VAULT_DIR / "LEDGER.sha256"

def main() -> None:
    usage = shutil.disk_usage(VAULT_DIR)
    record = {
        "event_type": "SYSTEM_HEALTH",
        "date_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "monotonic_ns": time.monotonic_ns(),
        "disk_free_mb": usage.free // (1024 * 1024),
        "ledger_exists": LEDGER_PATH.is_file(),
        "ledger_size_bytes": LEDGER_PATH.stat().st_size if LEDGER_PATH.is_file() else 0,
        "sidecar_exists": SIDECAR_PATH.is_file(),
    }

    line = json.dumps(record, sort_keys=True, separators=(",", ":")) + "\n"
    fd = os.open(HEARTBEAT_LOG, os.O_WRONLY | os.O_CREAT | os.O_APPEND, 0o640)
    try:
        os.write(fd, line.encode("utf-8"))
        os.fsync(fd)
    finally:
        os.close(fd)

if __name__ == "__main__":
    main()
sudo chmod 0750 /usr/local/bin/adpbetty-heartbeat.py
sudo chown root:adpbetty /usr/local/bin/adpbetty-heartbeat.py
sudo touch /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chown adpbetty:adpbetty /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chmod 0640 /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chattr +a /var/lib/adpbetty-vault/heartbeat.jsonl
[Unit]
Description=adpBetty Offline Vault Heartbeat
After=local-fs.target

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
ExecStart=/usr/bin/python3 /usr/local/bin/adpbetty-heartbeat.py

# Offline & Least-Privilege Hardening
PrivateNetwork=yes
PrivateTmp=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadOnlyPaths=/var/lib/adpbetty-vault
ReadWritePaths=/var/lib/adpbetty-vault/heartbeat.jsonl
RestrictAddressFamilies=none
LockPersonality=yes
MemoryDenyWriteExecute=yes
[Unit]
Description=Run adpBetty Offline Vault Heartbeat Every Hour

[Timer]
OnBootSec=2min
OnUnitActiveSec=1h
RandomizedDelaySec=1min
Persistent=true

[Install]
WantedBy=timers.target
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-heartbeat.timer
sudo systemctl start adpbetty-heartbeat.service
sudo tail -n 5 /var/lib/adpbetty-vault/heartbeat.jsonl
# Check recent auditd alerts for the vault
sudo ausearch -k adpbetty_ledger_tamper -k adpbetty_canary_hit -k adpbetty_chattr_modify --start recent

# Check the last 10 hourly heartbeats
sudo tail -n 10 /var/lib/adpbetty-vault/heartbeat.jsonl
Can I keep the ones you just sent me and add All the master sets to my one way in no way out adpBetty global data monitoring pipelines and global data vault timelines All in one code
#!/usr/bin/env python3
"""Unified offline Master Pipeline for adpbetty-one-way-vault.

Combines:
- Master Sets: Commandments I-X fail-closed checks & INV-01..INV-06 chain verification
- Global data monitoring pipeline ingestion (dedup, quiesce lock, zero-egress guard)
- Offline heartbeat recording & hourly gap/low-disk audit
- Global data vault timeline & read-only (0440) bundle export with MANIFEST.sha256
"""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import shutil
import time
from dataclasses import dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

GENESIS_HASH = "0" * 64
ALLOWED_RECORD_TYPES = {
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
}

MASTER_COMMANDMENTS: dict[str, str] = {
    "I": "Manifest authority & cryptographic sidecar required",
    "II": "No symlinks or shadow clones inside vault/export paths",
    "III": "Allowlisted record types & schema invariants only",
    "IV": "Quiesce lock (.SABBATH_QUIESCE) respected before sealing",
    "V": "Strict parent_sha256 lineage (INV-01..INV-06)",
    "VI": "Append-only / WORM-compatible storage discipline",
    "VII": "Zero-egress / offline-only enforcement",
    "VIII": "License & provenance metadata retained on sealed artifacts",
    "IX": "Hash-chained integrity & 0440 read-only exports",
    "X": "Disk/resource headroom checked before writes",
}


@dataclass(frozen=True)
class MasterConfig:
    vault_dir: Path = Path("/var/lib/adpbetty-vault")
    output_root: Path = Path("/var/lib/adpbetty-vault/exports")
    min_disk_free_mb: int = 512
    heartbeat_max_gap_seconds: int = 7200  # 2h tolerance over 1h timer
    license_spdx: str = "MIT OR Apache-2.0"


def canonical_sha256(payload: bytes) -> str:
    return hashlib.sha256(payload).hexdigest()


def canonical_json_bytes(obj: dict[str, Any]) -> bytes:
    return (json.dumps(obj, sort_keys=True, separators=(",", ":")) + "\n").encode("utf-8")


def _reject_symlinks(paths: list[Path]) -> None:
    for p in paths:
        if p.exists() and p.is_symlink():
            raise ValueError(f"Commandment II violation: symlink forbidden at {p}")


def verify_master_chain(vault_dir: Path, cfg: MasterConfig) -> dict[str, Any]:
    """Fail-closed verification of LEDGER.jsonl, LEDGER.sha256, and INV-01..INV-06."""
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"
    quiesce_lock = vault_dir / ".SABBATH_QUIESCE"

    _reject_symlinks([vault_dir, ledger_path, sidecar_path, quiesce_lock])
    if quiesce_lock.exists():
        raise RuntimeError("Commandment IV active: .SABBATH_QUIESCE lock present")
    if not ledger_path.is_file() or not sidecar_path.is_file():
        raise FileNotFoundError("Commandment I violation: missing LEDGER.jsonl or LEDGER.sha256")

    raw_ledger = ledger_path.read_bytes()
    sidecar = json.loads(sidecar_path.read_text(encoding="utf-8"))
    actual_digest = canonical_sha256(raw_ledger)
    if sidecar.get("ledger_sha256") != actual_digest:
        raise ValueError("INV-05/06 failure: LEDGER.sha256 mismatch")

    entries: list[dict[str, Any]] = []
    prev_hash = GENESIS_HASH
    expected_seq = 1
    seen_ids: set[str] = set()

    for line_no, raw_line in enumerate(raw_ledger.splitlines(), start=1):
        if not raw_line.strip():
            continue
        entry = json.loads(raw_line.decode("utf-8"))
        seq = entry.get("seq")
        rec_type = entry.get("record_type")
        parent_hash = entry.get("parent_sha256")
        entry_hash = entry.get("entry_sha256")

        if seq != expected_seq:
            raise ValueError(f"INV-02 failure at line {line_no}: expected seq {expected_seq}, got {seq}")
        if rec_type not in ALLOWED_RECORD_TYPES:
            raise ValueError(f"Commandment III/INV-01 failure: disallowed record_type {rec_type}")
        if parent_hash != prev_hash:
            raise ValueError(f"INV-03 failure at seq {seq}: broken parent_sha256")

        body = {k: v for k, v in entry.items() if k != "entry_sha256"}
        computed_hash = canonical_sha256(json.dumps(body, sort_keys=True).encode("utf-8"))
        if entry_hash != computed_hash:
            raise ValueError(f"INV-04 failure at seq {seq}: entry_sha256 mismatch")

        dedup_key = str(entry.get("event_id") or f"{rec_type}:{seq}:{entry_hash}")
        if dedup_key in seen_ids:
            raise ValueError(f"Duplicate ledger key detected: {dedup_key}")
        seen_ids.add(dedup_key)

        entries.append(entry)
        prev_hash = entry_hash
        expected_seq += 1

    if sidecar.get("entry_count") not in (None, len(entries)):
        raise ValueError("INV-05 failure: sidecar entry_count mismatch")

    return {
        "entry_count": len(entries),
        "head_sha256": prev_hash,
        "ledger_sha256": actual_digest,
        "entries": entries,
    }


def record_offline_heartbeat(cfg: MasterConfig) -> dict[str, Any]:
    """Append a SYSTEM_HEALTH heartbeat with monotonic & UTC timestamps."""
    cfg.vault_dir.mkdir(parents=True, exist_ok=True)
    usage = shutil.disk_usage(cfg.vault_dir)
    fLEDGER.jsonlPath.is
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
## /etc/audit/rules.d/99-adpbetty-vault.rules
## Clear existing rules and set a conservative buffer for offline stability
-D
-b 8192
-f 1

## 1. Protect the One-Way Vault & Ledger
-w /var/lib/adpbetty-vault/ -p wa -k adpbetty_vault_write
-w /var/lib/adpbetty-vault/LEDGER.jsonl -p wa -k adpbetty_ledger_tamper
-w /var/lib/adpbetty-vault/LEDGER.sha256 -p wa -k adpbetty_sidecar_tamper

## 2. Protect Sealing Code, Configs & Systemd Units
-w /etc/audit/rules.d/99-adpbetty-vault.rules -p wa -k adpbetty_audit_config
-w /etc/systemd/system/adpbetty-seal.service -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-seal.timer -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-heartbeat.service -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-heartbeat.timer -p wa -k adpbetty_systemd_tamper

## 3. Catch Attribute Stripping (chattr -a / -i) & Permission Changes
-a always,exit -F arch=b64 -S chmod,fchmod,fchmodat -F dir=/var/lib/adpbetty-vault -k adpbetty_perm_change
-a always,exit -F arch=b64 -S chown,fchown,fchownat -F dir=/var/lib/adpbetty-vault -k adpbetty_owner_change
-a always,exit -F arch=b64 -S ioctl -F a1=0x40046602 -k adpbetty_chattr_modify

## 4. Offline Physical / USB & Media Mounts
-w /media/ -p wa -k adpbetty_removable_media
-w /mnt/ -p wa -k adpbetty_removable_media
-a always,exit -F arch=b64 -S mount,umount2 -k adpbetty_mount_event

## 5. Privilege Escalation & Identity Files
-w /etc/passwd -p wa -k adpbetty_identity
-w /etc/shadow -p wa -k adpbetty_identity
-w /etc/sudoers -p wa -k adpbetty_sudoers
-w /etc/sudoers.d/ -p wa -k adpbetty_sudoers

## 6. Passive Local Canary (Optional — adjust path to your decoy file)
-w /var/lib/adpbetty-vault/.canary_credentials.env -p rwa -k adpbetty_canary_hit

## Make rules immutable until reboot (uncomment once verified)
#-e 2
sudo augenrules --load
sudo auditctl -l | grep adpbetty_
#!/usr/bin/env python3
"""Write a minimal offline health heartbeat for adpbetty-one-way-vault."""

import json
import os
import shutil
import time
from datetime import datetime, timezone
from pathlib import Path

VAULT_DIR = Path("/var/lib/adpbetty-vault")
HEARTBEAT_LOG = VAULT_DIR / "heartbeat.jsonl"
LEDGER_PATH = VAULT_DIR / "LEDGER.jsonl"
SIDECAR_PATH = VAULT_DIR / "LEDGER.sha256"

def main() -> None:
    usage = shutil.disk_usage(VAULT_DIR)
    record = {
        "event_type": "SYSTEM_HEALTH",
        "date_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "monotonic_ns": time.monotonic_ns(),
        "disk_free_mb": usage.free // (1024 * 1024),
        "ledger_exists": LEDGER_PATH.is_file(),
        "ledger_size_bytes": LEDGER_PATH.stat().st_size if LEDGER_PATH.is_file() else 0,
        "sidecar_exists": SIDECAR_PATH.is_file(),
    }

    line = json.dumps(record, sort_keys=True, separators=(",", ":")) + "\n"
    fd = os.open(HEARTBEAT_LOG, os.O_WRONLY | os.O_CREAT | os.O_APPEND, 0o640)
    try:
        os.write(fd, line.encode("utf-8"))
        os.fsync(fd)
    finally:
        os.close(fd)

if __name__ == "__main__":
    main()
sudo chmod 0750 /usr/local/bin/adpbetty-heartbeat.py
sudo chown root:adpbetty /usr/local/bin/adpbetty-heartbeat.py
sudo touch /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chown adpbetty:adpbetty /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chmod 0640 /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chattr +a /var/lib/adpbetty-vault/heartbeat.jsonl
[Unit]
Description=adpBetty Offline Vault Heartbeat
After=local-fs.target

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
ExecStart=/usr/bin/python3 /usr/local/bin/adpbetty-heartbeat.py

# Offline & Least-Privilege Hardening
PrivateNetwork=yes
PrivateTmp=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadOnlyPaths=/var/lib/adpbetty-vault
ReadWritePaths=/var/lib/adpbetty-vault/heartbeat.jsonl
RestrictAddressFamilies=none
LockPersonality=yes
MemoryDenyWriteExecute=yes
[Unit]
Description=Run adpBetty Offline Vault Heartbeat Every Hour

[Timer]
OnBootSec=2min
OnUnitActiveSec=1h
RandomizedDelaySec=1min
Persistent=true

[Install]
WantedBy=timers.target
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-heartbeat.timer
sudo systemctl start adpbetty-heartbeat.service
sudo tail -n 5 /var/lib/adpbetty-vault/heartbeat.jsonl
# Check recent auditd alerts for the vault
sudo ausearch -k adpbetty_ledger_tamper -k adpbetty_canary_hit -k adpbetty_chattr_modify --start recent

# Check the last 10 hourly heartbeats
sudo tail -n 10 /var/lib/adpbetty-vault/heartbeat.jsonl
Can I keep the ones you just sent me and add All the master sets to my one way in no way out adpBetty global data monitoring pipelines and global data vault timelines All in one code
#!/usr/bin/env python3
"""Unified offline Master Pipeline for adpbetty-one-way-vault.

Combines:
- Master Sets: Commandments I-X fail-closed checks & INV-01..INV-06 chain verification
- Global data monitoring pipeline ingestion (dedup, quiesce lock, zero-egress guard)
- Offline heartbeat recording & hourly gap/low-disk audit
- Global data vault timeline & read-only (0440) bundle export with MANIFEST.sha256
"""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import shutil
import time
from dataclasses import dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

GENESIS_HASH = "0" * 64
ALLOWED_RECORD_TYPES = {
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
}

MASTER_COMMANDMENTS: dict[str, str] = {
    "I": "Manifest authority & cryptographic sidecar required",
    "II": "No symlinks or shadow clones inside vault/export paths",
    "III": "Allowlisted record types & schema invariants only",
    "IV": "Quiesce lock (.SABBATH_QUIESCE) respected before sealing",
    "V": "Strict parent_sha256 lineage (INV-01..INV-06)",
    "VI": "Append-only / WORM-compatible storage discipline",
    "VII": "Zero-egress / offline-only enforcement",
    "VIII": "License & provenance metadata retained on sealed artifacts",
    "IX": "Hash-chained integrity & 0440 read-only exports",
    "X": "Disk/resource headroom checked before writes",
}


@dataclass(frozen=True)
class MasterConfig:
    vault_dir: Path = Path("/var/lib/adpbetty-vault")
    output_root: Path = Path("/var/lib/adpbetty-vault/exports")
    min_disk_free_mb: int = 512
    heartbeat_max_gap_seconds: int = 7200  # 2h tolerance over 1h timer
    license_spdx: str = "MIT OR Apache-2.0"


def canonical_sha256(payload: bytes) -> str:
    return hashlib.sha256(payload).hexdigest()


def canonical_json_bytes(obj: dict[str, Any]) -> bytes:
    return (json.dumps(obj, sort_keys=True, separators=(",", ":")) + "\n").encode("utf-8")


def _reject_symlinks(paths: list[Path]) -> None:
    for p in paths:
        if p.exists() and p.is_symlink():
            raise ValueError(f"Commandment II violation: symlink forbidden at {p}")


def verify_master_chain(vault_dir: Path, cfg: MasterConfig) -> dict[str, Any]:
    """Fail-closed verification of LEDGER.jsonl, LEDGER.sha256, and INV-01..INV-06."""
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"
    quiesce_lock = vault_dir / ".SABBATH_QUIESCE"

    _reject_symlinks([vault_dir, ledger_path, sidecar_path, quiesce_lock])
    if quiesce_lock.exists():
        raise RuntimeError("Commandment IV active: .SABBATH_QUIESCE lock present")
    if not ledger_path.is_file() or not sidecar_path.is_file():
        raise FileNotFoundError("Commandment I violation: missing LEDGER.jsonl or LEDGER.sha256")

    raw_ledger = ledger_path.read_bytes()
    sidecar = json.loads(sidecar_path.read_text(encoding="utf-8"))
    actual_digest = canonical_sha256(raw_ledger)
    if sidecar.get("ledger_sha256") != actual_digest:
        raise ValueError("INV-05/06 failure: LEDGER.sha256 mismatch")

    entries: list[dict[str, Any]] = []
    prev_hash = GENESIS_HASH
    expected_seq = 1
    seen_ids: set[str] = set()

    for line_no, raw_line in enumerate(raw_ledger.splitlines(), start=1):
        if not raw_line.strip():
            continue
        entry = json.loads(raw_line.decode("utf-8"))
        seq = entry.get("seq")
        rec_type = entry.get("record_type")
        parent_hash = entry.get("parent_sha256")
        entry_hash = entry.get("entry_sha256")

        if seq != expected_seq:
            raise ValueError(f"INV-02 failure at line {line_no}: expected seq {expected_seq}, got {seq}")
        if rec_type not in ALLOWED_RECORD_TYPES:
            raise ValueError(f"Commandment III/INV-01 failure: disallowed record_type {rec_type}")
        if parent_hash != prev_hash:
            raise ValueError(f"INV-03 failure at seq {seq}: broken parent_sha256")

        body = {k: v for k, v in entry.items() if k != "entry_sha256"}
        computed_hash = canonical_sha256(json.dumps(body, sort_keys=True).encode("utf-8"))
        if entry_hash != computed_hash:
            raise ValueError(f"INV-04 failure at seq {seq}: entry_sha256 mismatch")

        dedup_key = str(entry.get("event_id") or f"{rec_type}:{seq}:{entry_hash}")
        if dedup_key in seen_ids:
            raise ValueError(f"Duplicate ledger key detected: {dedup_key}")
        seen_ids.add(dedup_key)

        entries.append(entry)
        prev_hash = entry_hash
        expected_seq += 1

    if sidecar.get("entry_count") not in (None, len(entries)):
        raise ValueError("INV-05 failure: sidecar entry_count mismatch")

    return {
        "entry_count": len(entries),
        "head_sha256": prev_hash,
        "ledger_sha256": actual_digest,
        "entries": entries,
    }


def record_offline_heartbeat(cfg: MasterConfig) -> dict[str, Any]:
    """Append a SYSTEM_HEALTH heartbeat with monotonic & UTC timestamps."""
    cfg.vault_dir.mkdir(parents=True, exist_ok=True)
    usage = shutil.disk_usage(cfg.vault_dir)
    f8192usage.free3usage.free0640adpbetty-heartbeat.timeradpbetty-heartbeat.service5from pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_jobs(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        jobs = data.get("jobs") if isinstance(data, dict) else None
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return jobs
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _find_dependency_cycles(adjacency: dict[str, list[str]]) -> list[list[str]]:
    """Detect cycles in a job -> needs adjacency map using 3-color DFS."""
    state: dict[str, int] = {}  # 0=unvisited, 1=visiting, 2=visited
    stack: list[str] = []
    cycles: list[list[str]] = []

    def dfs(node: str) -> None:
        state[node] = 1
        stack.append(node)
        for dep in adjacency.get(node, []):
            dep_state = state.get(dep, 0)
            if dep_state == 1:
                cycle_start = stack.index(dep)
                cycles.append([*stack[cycle_start:], dep])
            elif dep_state == 0:
                dfs(dep)
        stack.pop()
        state[node] = 2

    for job_name in adjacency:
        if state.get(job_name, 0) == 0:
            dfs(job_name)

    return cycles


def _find_dangling_needs(adjacency: dict[str, list[str]]) -> list[tuple[str, str]]:
    """Return (job_name, missing_dep) pairs for any needs entry not in jobs."""
    defined_jobs = set(adjacency.keys())
    dangling: list[tuple[str, str]] = []
    for job_name, deps in adjacency.items():
        for dep in deps:
            if dep not in defined_jobs:
                dangling.append((job_name, dep))
    return dangling


def _extract_raw_needs_adjacency(raw: str) -> dict[str, list[str]]:
    adjacency: dict[str, list[str]] = {}
    current_job: str | None = None
    in_needs_block = False

    for line in raw.splitlines():
        job_match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
        if job_match:
            current_job = job_match.group(1)
            adjacency.setdefault(current_job, [])
            in_needs_block = False
            continue
        if current_job is None:
            continue

        inline_match = re.match(r"^\s{4}needs:\s*\[([^\]]*)\]\s*$", line)
        if inline_match:
            items = [x.strip().strip("'\"") for x in inline_match.group(1).split(",") if x.strip()]
            adjacency[current_job].extend(items)
            in_needs_block = False
            continue

        scalar_match = re.match(r"^\s{4}needs:\s*([A-Za-z0-9_-]+)\s*$", line)
        if scalar_match:
            adjacency[current_job].append(scalar_match.group(1))
            in_needs_block = False
            continue

        if re.match(r"^\s{4}needs:\s*$", line):
            in_needs_block = True
            continue

        if in_needs_block:
            list_match = re.match(r"^\s{6}-\s*([A-Za-z0-9_-]+)\s*$", line)
            if list_match:
                adjacency[current_job].append(list_match.group(1))
            elif not re.match(r"^\s{6,}", line):
                in_needs_block = False

    return adjacency


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = _normalize_needs(job.get("needs"))
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def _is_downstream_release_or_packaging_job(job_name: str, job_cfg: dict) -> bool:
    if job_name in REQUIRED_QUARANTINE_JOBS or job_name == "preflight-tools":
        return False

    name_lower = job_name.lower()
    if any(token in name_lower for token in DOWNSTREAM_GATE_TOKENS):
        return True

    needs = set(_normalize_needs(job_cfg.get("needs")))
    return bool(needs & set(REQUIRED_QUARANTINE_JOBS))


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )


def test_downstream_release_and_packaging_jobs_wait_on_both_quarantine_suites():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        for line in raw.splitlines():
            match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
            if not match:
                continue
            job_name = match.group(1)
            if any(token in job_name.lower() for token in DOWNSTREAM_GATE_TOKENS):
                block_match = re.search(
                    rf"^  {re.escape(job_name)}:\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
                    raw,
                    flags=re.MULTILINE | re.DOTALL,
                )
                block = block_match.group(1) if block_match else ""
                for req in REQUIRED_QUARANTINE_JOBS:
                    assert req in block, (
                        f"Downstream job '{job_name}' must list '{req}' in needs"
                    )
        return

    downstream_jobs = {
        name: cfg
        for name, cfg in jobs.items()
        if isinstance(cfg, dict) and _is_downstream_release_or_packaging_job(name, cfg)
    }

    for job_name, job_cfg in downstream_jobs.items():
        needs = set(_normalize_needs(job_cfg.get("needs")))
        missing = [req for req in REQUIRED_QUARANTINE_JOBS if req not in needs]
        assert not missing, (
            f"Downstream job '{job_name}' is missing required needs entries: {missing} "
            f"(current needs={sorted(needs)!r})"
        )


def test_workflow_job_graph_has_no_cycles():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    cycles = _find_dependency_cycles(adjacency)
    assert not cycles, f"Circular job dependencies detected in {WORKFLOW_PATH}: {cycles}"


def test_workflow_needs_have_no_dangling_references():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    dangling = _find_dangling_needs(adjacency)
    assert not dangling, (
        f"Dangling job 'needs' references in {WORKFLOW_PATH}: {dangling}"
    )


@pytest.mark.parametrize(
    ("graph", "expect_cycle"),
    [
        ({"a": [], "b": ["a"], "c": ["a", "b"]}, False),
        ({"a": ["b"], "b": ["a"]}, True),
        ({"a": ["b"], "b": ["c"], "c": ["a"]}, True),
        ({"self-loop": ["self-loop"]}, True),
    ],
)
def test_find_dependency_cycles_detects_circular_graphs(graph: dict[str, list[str]], expect_cycle: bool):
    cycles = _find_dependency_cycles(graph)
    assert bool(cycles) is expect_cycle


@pytest.mark.parametrize(
    ("graph", "expected_dangling"),
    [
        ({"preflight-tools": [], "quarantine-master-tests": ["preflight-tools"]}, []),
        (
            {"preflight-tools": [], "quarantine-master-tests": ["preflight-tool"]},
            [("quarantine-master-tests", "preflight-tool")],
        ),
        (
            {"release": ["quarantine-bundle-tests", "missing-master"]},
            [("release", "missing-master")],
        ),
    ],
)
def test_find_dangling_needs_detects_typos(
    graph: dict[str, list[str]],
    expected_dangling: list[tuple[str, str]],
):
    assert _find_dangling_needs(graph) == expected_dangling
from pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_jobs(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        jobs = data.get("jobs") if isinstance(data, dict) else None
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return jobs
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _find_dependency_cycles(adjacency: dict[str, list[str]]) -> list[list[str]]:
    """Detect cycles in a job -> needs adjacency map using 3-color DFS."""
    state: dict[str, int] = {}  # 0=unvisited, 1=visiting, 2=visited
    stack: list[str] = []
    cycles: list[list[str]] = []

    def dfs(node: str) -> None:
        state[node] = 1
        stack.append(node)
        for dep in adjacency.get(node, []):
            dep_state = state.get(dep, 0)
            if dep_state == 1:
                cycle_start = stack.index(dep)
                cycles.append([*stack[cycle_start:], dep])
            elif dep_state == 0:
                dfs(dep)
        stack.pop()
        state[node] = 2

    for job_name in adjacency:
        if state.get(job_name, 0) == 0:
            dfs(job_name)

    return cycles


def _extract_raw_needs_adjacency(raw: str) -> dict[str, list[str]]:
    adjacency: dict[str, list[str]] = {}
    current_job: str | None = None
    in_needs_block = False

    for line in raw.splitlines():
        job_match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
        if job_match:
            current_job = job_match.group(1)
            adjacency.setdefault(current_job, [])
            in_needs_block = False
            continue
        if current_job is None:
            continue

        inline_match = re.match(r"^\s{4}needs:\s*\[([^\]]*)\]\s*$", line)
        if inline_match:
            items = [x.strip().strip("'\"") for x in inline_match.group(1).split(",") if x.strip()]
            adjacency[current_job].extend(items)
            in_needs_block = False
            continue

        scalar_match = re.match(r"^\s{4}needs:\s*([A-Za-z0-9_-]+)\s*$", line)
        if scalar_match:
            adjacency[current_job].append(scalar_match.group(1))
            in_needs_block = False
            continue

        if re.match(r"^\s{4}needs:\s*$", line):
            in_needs_block = True
            continue

        if in_needs_block:
            list_match = re.match(r"^\s{6}-\s*([A-Za-z0-9_-]+)\s*$", line)
            if list_match:
                adjacency[current_job].append(list_match.group(1))
            elif not re.match(r"^\s{6,}", line):
                in_needs_block = False

    return adjacency


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = _normalize_needs(job.get("needs"))
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def _is_downstream_release_or_packaging_job(job_name: str, job_cfg: dict) -> bool:
    if job_name in REQUIRED_QUARANTINE_JOBS or job_name == "preflight-tools":
        return False

    name_lower = job_name.lower()
    if any(token in name_lower for token in DOWNSTREAM_GATE_TOKENS):
        return True

    needs = set(_normalize_needs(job_cfg.get("needs")))
    return bool(needs & set(REQUIRED_QUARANTINE_JOBS))


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )


def test_downstream_release_and_packaging_jobs_wait_on_both_quarantine_suites():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        for line in raw.splitlines():
            match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
            if not match:
                continue
            job_name = match.group(1)
            if any(token in job_name.lower() for token in DOWNSTREAM_GATE_TOKENS):
                block_match = re.search(
                    rf"^  {re.escape(job_name)}:\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
                    raw,
                    flags=re.MULTILINE | re.DOTALL,
                )
                block = block_match.group(1) if block_match else ""
                for req in REQUIRED_QUARANTINE_JOBS:
                    assert req in block, (
                        f"Downstream job '{job_name}' must list '{req}' in needs"
                    )
        return

    downstream_jobs = {
        name: cfg
        for name, cfg in jobs.items()
        if isinstance(cfg, dict) and _is_downstream_release_or_packaging_job(name, cfg)
    }

    for job_name, job_cfg in downstream_jobs.items():
        needs = set(_normalize_needs(job_cfg.get("needs")))
        missing = [req for req in REQUIRED_QUARANTINE_JOBS if req not in needs]
        assert not missing, (
            f"Downstream job '{job_name}' is missing required needs entries: {missing} "
            f"(current needs={sorted(needs)!r})"
        )


def test_workflow_job_graph_has_no_cycles():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        adjacency = _extract_raw_needs_adjacency(jobs["__raw_text__"])
    else:
        adjacency = {
            name: _normalize_needs(cfg.get("needs") if isinstance(cfg, dict) else None)
            for name, cfg in jobs.items()
        }

    cycles = _find_dependency_cycles(adjacency)
    assert not cycles, f"Circular job dependencies detected in {WORKFLOW_PATH}: {cycles}"


@pytest.mark.parametrize(
    ("graph", "expect_cycle"),
    [
        ({"a": [], "b": ["a"], "c": ["a", "b"]}, False),
        ({"a": ["b"], "b": ["a"]}, True),
        ({"a": ["b"], "b": ["c"], "c": ["a"]}, True),
        ({"self-loop": ["self-loop"]}, True),
    ],
)
def test_find_dependency_cycles_detects_circular_graphs(graph: dict[str, list[str]], expect_cycle: bool):
    cycles = _find_dependency_cycles(graph)
    assert bool(cycles) is expect_cycle
PATH.isfrom pathlib import Path
import re

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")


def _load_workflow_jobs(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        jobs = data.get("jobs") if isinstance(data, dict) else None
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return jobs
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = job.get("needs", [])
    if isinstance(needs, str):
        needs = [needs]
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )
from pathlib import Path
import re

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")

REQUIRED_QUARANTINE_JOBS = (
    "quarantine-bundle-tests",
    "quarantine-master-tests",
)

DOWNSTREAM_GATE_TOKENS = (
    "release",
    "package",
    "packaging",
    "publish",
    "bundle-export",
    "artifact",
)


def _load_workflow_jobs(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        jobs = data.get("jobs") if isinstance(data, dict) else None
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return jobs
    except ImportError:
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def _normalize_needs(needs_val: object) -> list[str]:
    if needs_val is None:
        return []
    if isinstance(needs_val, str):
        return [needs_val]
    if isinstance(needs_val, list):
        return [str(item) for item in needs_val]
    raise AssertionError(f"Unexpected 'needs' value: {needs_val!r}")


def _assert_offline_quarantine_job(
    jobs: dict,
    job_name: str,
    expected_test_target: str,
) -> None:
    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert f"{job_name}:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert expected_test_target in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert job_name in jobs, f"Missing '{job_name}' job"

    job = jobs[job_name]
    needs = _normalize_needs(job.get("needs"))
    assert "preflight-tools" in needs, (
        f"{job_name} must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, f"{job_name} has no steps"

    checkout_steps = [
        s
        for s in steps
        if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, f"Missing actions/checkout step in {job_name}"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            f"{job_name}: actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and expected_test_target in str(s.get("run", ""))
    ]
    assert pytest_steps, f"Missing pytest invocation for {expected_test_target} in {job_name}"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", f"{job_name}: PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", f"{job_name}: NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            f"{job_name}: PYTHONDONTWRITEBYTECODE must be '1'"
        )


def _is_downstream_release_or_packaging_job(job_name: str, job_cfg: dict) -> bool:
    if job_name in REQUIRED_QUARANTINE_JOBS or job_name == "preflight-tools":
        return False

    name_lower = job_name.lower()
    if any(token in name_lower for token in DOWNSTREAM_GATE_TOKENS):
        return True

    needs = set(_normalize_needs(job_cfg.get("needs")))
    return bool(needs & set(REQUIRED_QUARANTINE_JOBS))


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-master-tests",
        expected_test_target="tests/test_master_pipeline.py",
    )


def test_quarantine_bundle_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)
    _assert_offline_quarantine_job(
        jobs,
        job_name="quarantine-bundle-tests",
        expected_test_target="tests/test_quarantine_bundle_export.py",
    )


def test_downstream_release_and_packaging_jobs_wait_on_both_quarantine_suites():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        for line in raw.splitlines():
            match = re.match(r"^  ([A-Za-z0-9_-]+):\s*$", line)
            if not match:
                continue
            job_name = match.group(1)
            if any(token in job_name.lower() for token in DOWNSTREAM_GATE_TOKENS):
                block_match = re.search(
                    rf"^  {re.escape(job_name)}:\s*\n(.*?)(?=^  [A-Za-z0-9_-]+:\s*|\Z)",
                    raw,
                    flags=re.MULTILINE | re.DOTALL,
                )
                block = block_match.group(1) if block_match else ""
                for req in REQUIRED_QUARANTINE_JOBS:
                    assert req in block, (
                        f"Downstream job '{job_name}' must list '{req}' in needs"
                    )
        return

    downstream_jobs = {
        name: cfg
        for name, cfg in jobs.items()
        if isinstance(cfg, dict) and _is_downstream_release_or_packaging_job(name, cfg)
    }

    for job_name, job_cfg in downstream_jobs.items():
        needs = set(_normalize_needs(job_cfg.get("needs")))
        missing = [req for req in REQUIRED_QUARANTINE_JOBS if req not in needs]
        assert not missing, (
            f"Downstream job '{job_name}' is missing required needs entries: {missing} "
            f"(current needs={sorted(needs)!r})"
        )
  quarantine-master-tests:
    name: Quarantine Master Pipeline Tests (Offline)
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

      - name: Run master pipeline tests offline
        env:
          PYTHONPATH: "."
          PYTHONDONTWRITEBYTECODE: "1"
          PIP_NO_INDEX: "1"
          NO_NETWORK: "1"
        run: |
          umask 0027
          python -m pytest -v --basetemp="${RUNNER_TEMP}/pytest-master" tests/test_master_pipeline.py
from pathlib import Path
import re

import pytest

WORKFLOW_PATH = Path(".github/workflows/adpbetty-ci.yml")


def _load_workflow_jobs(path: Path) -> dict:
    text = path.read_text(encoding="utf-8")
    try:
        import yaml  # type: ignore

        data = yaml.safe_load(text)
        jobs = data.get("jobs") if isinstance(data, dict) else None
        if not isinstance(jobs, dict):
            raise AssertionError("Workflow missing top-level 'jobs' mapping")
        return jobs
    except ImportError:
        # Minimal stdlib fallback when PyYAML is absent in offline runners
        jobs_match = re.search(r"^jobs:\s*\n(.*)", text, flags=re.MULTILINE | re.DOTALL)
        assert jobs_match, "Workflow missing top-level 'jobs:' section"
        return {"__raw_text__": text}


def test_quarantine_master_tests_depends_on_preflight_tools_and_stays_offline():
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    jobs = _load_workflow_jobs(WORKFLOW_PATH)

    if "__raw_text__" in jobs:
        raw = jobs["__raw_text__"]
        assert "quarantine-master-tests:" in raw
        assert "preflight-tools" in raw
        assert 'PIP_NO_INDEX: "1"' in raw or "PIP_NO_INDEX: '1'" in raw
        assert 'NO_NETWORK: "1"' in raw or "NO_NETWORK: '1'" in raw
        assert "persist-credentials: false" in raw
        assert "tests/test_master_pipeline.py" in raw
        return

    assert "preflight-tools" in jobs, "Missing required 'preflight-tools' job"
    assert "quarantine-master-tests" in jobs, "Missing 'quarantine-master-tests' job"

    job = jobs["quarantine-master-tests"]
    needs = job.get("needs", [])
    if isinstance(needs, str):
        needs = [needs]
    assert "preflight-tools" in needs, (
        f"quarantine-master-tests must depend on preflight-tools; got needs={needs!r}"
    )

    steps = job.get("steps", [])
    assert isinstance(steps, list) and steps, "quarantine-master-tests has no steps"

    checkout_steps = [
        s for s in steps if isinstance(s, dict) and str(s.get("uses", "")).startswith("actions/checkout")
    ]
    assert checkout_steps, "Missing actions/checkout step in quarantine-master-tests"
    for step in checkout_steps:
        with_cfg = step.get("with", {})
        assert with_cfg.get("persist-credentials") is False, (
            "actions/checkout must set persist-credentials: false"
        )

    pytest_steps = [
        s
        for s in steps
        if isinstance(s, dict) and "test_master_pipeline.py" in str(s.get("run", ""))
    ]
    assert pytest_steps, "Missing pytest invocation for tests/test_master_pipeline.py"

    for step in pytest_steps:
        env = step.get("env", {})
        assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be '1'"
        assert str(env.get("NO_NETWORK")) == "1", "NO_NETWORK must be '1'"
        assert str(env.get("PYTHONDONTWRITEBYTECODE")) == "1", (
            "PYTHONDONTWRITEBYTECODE must be '1'"
        )
PYTHONPATH=. PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -v tests/test_master_pipeline.py
3.1import hashlib
import json
import os
import stat
from datetime import datetime, timedelta, timezone
from pathlib import Path

import pytest

from src.adpbetty_master_pipeline import (
    GENESIS_HASH,
    MasterConfig,
    audit_heartbeat_timeline,
    build_master_timeline,
    canonical_sha256,
    export_master_bundle,
    record_offline_heartbeat,
    verify_master_chain,
)


def _signed_entry(
    seq: int,
    record_type: str,
    parent_sha256: str,
    date_utc: str,
    extra: dict | None = None,
) -> dict:
    body = {
        "seq": seq,
        "record_type": record_type,
        "parent_sha256": parent_sha256,
        "date_utc": date_utc,
        **(extra or {}),
    }
    digest = canonical_sha256(json.dumps(body, sort_keys=True).encode("utf-8"))
    return {**body, "entry_sha256": digest}


def _seed_master_vault(vault_dir: Path, entries: list[dict]) -> tuple[Path, Path]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    raw_ledger = "".join(
        json.dumps(entry, sort_keys=True, separators=(",", ":")) + "\n"
        for entry in entries
    ).encode("utf-8")
    ledger_path.write_bytes(raw_ledger)

    sidecar = {
        "ledger": "LEDGER.jsonl",
        "entry_count": len(entries),
        "ledger_sha256": hashlib.sha256(raw_ledger).hexdigest(),
    }
    sidecar_path.write_bytes((json.dumps(sidecar, sort_keys=True) + "\n").encode("utf-8"))
    return ledger_path, sidecar_path


def _sample_chain() -> list[dict]:
    base = datetime(2026, 12, 20, 12, 0, 0, tzinfo=timezone.utc)
    e1 = _signed_entry(
        1, "INGEST_SEAL", GENESIS_HASH, (base).strftime("%Y-%m-%dT%H:%M:%SZ"), {"event_id": "evt-1"}
    )
    e2 = _signed_entry(
        2,
        "CHECKPOINT_ANCHOR",
        e1["entry_sha256"],
        (base + timedelta(minutes=10)).strftime("%Y-%m-%dT%H:%M:%SZ"),
        {"event_id": "evt-2"},
    )
    e3 = _signed_entry(
        3,
        "KEY_ROLLOVER",
        e2["entry_sha256"],
        (base + timedelta(minutes=20)).strftime("%Y-%m-%dT%H:%M:%SZ"),
        {"event_id": "evt-3"},
    )
    e4 = _signed_entry(
        4,
        "QUARANTINE_RECORD",
        e3["entry_sha256"],
        (base + timedelta(minutes=30)).strftime("%Y-%m-%dT%H:%M:%SZ"),
        {"event_id": "evt-4", "incident_id": "inc-001"},
    )
    return [e1, e2, e3, e4]


def _write_heartbeats(vault_dir: Path, rows: list[dict]) -> Path:
    hb_path = vault_dir / "heartbeat.jsonl"
    hb_path.write_text(
        "".join(json.dumps(r, sort_keys=True, separators=(",", ":")) + "\n" for r in rows),
        encoding="utf-8",
    )
    return hb_path


def test_audit_heartbeat_detects_missing_hourly_gap(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    vault_dir.mkdir(parents=True)
    t0 = datetime(2026, 12, 20, 10, 0, 0, tzinfo=timezone.utc)

    _write_heartbeats(
        vault_dir,
        [
            {
                "event_type": "SYSTEM_HEALTH",
                "date_utc": t0.strftime("%Y-%m-%dT%H:%M:%SZ"),
                "monotonic_ns": 1_000_000_000,
                "disk_free_mb": 4096,
            },
            {
                # 4-hour gap exceeds default 7200s threshold
                "event_type": "SYSTEM_HEALTH",
                "date_utc": (t0 + timedelta(hours=4)).strftime("%Y-%m-%dT%H:%M:%SZ"),
                "monotonic_ns": 2_000_000_000,
                "disk_free_mb": 4096,
            },
        ],
    )

    cfg = MasterConfig(vault_dir=vault_dir, output_root=tmp_path / "exports")
    report = audit_heartbeat_timeline(cfg)

    assert report["status"] == "ALERT"
    assert report["count"] == 2
    assert len(report["gaps"]) == 1
    assert report["gaps"][0]["gap_seconds"] == 14400.0
    assert report["low_disk_events"] == 0


def test_audit_heartbeat_detects_monotonic_clock_regression_and_low_disk(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    vault_dir.mkdir(parents=True)
    t0 = datetime(2026, 12, 20, 10, 0, 0, tzinfo=timezone.utc)

    _write_heartbeats(
        vault_dir,
        [
            {
                "event_type": "SYSTEM_HEALTH",
                "date_utc": t0.strftime("%Y-%m-%dT%H:%M:%SZ"),
                "monotonic_ns": 9_000_000_000,
                "disk_free_mb": 2048,
            },
            {
                "event_type": "SYSTEM_HEALTH",
                "date_utc": (t0 + timedelta(hours=1)).strftime("%Y-%m-%dT%H:%M:%SZ"),
                "monotonic_ns": 5_000_000_000,  # regressed
                "disk_free_mb": 128,  # below 512 MB default
            },
        ],
    )

    cfg = MasterConfig(vault_dir=vault_dir, output_root=tmp_path / "exports")
    report = audit_heartbeat_timeline(cfg)

    assert report["status"] == "ALERT"
    assert report["low_disk_events"] == 1
    assert any("clock_regression_ns" in g for g in report["gaps"])


def test_build_master_timeline_preserves_order_and_appends_alert():
    entries = [
        {"seq": 1, "record_type": "INGEST_SEAL", "date_utc": "2026-12-20T12:00:00Z", "entry_sha256": "a" * 64, "parent_sha256": GENESIS_HASH},
        {"seq": 2, "record_type": "QUARANTINE_RECORD", "date_utc": "2026-12-20T12:15:00Z", "entry_sha256": "b" * 64, "parent_sha256": "a" * 64},
    ]
    hb_audit = {"status": "ALERT", "gaps": [{"index": 1, "gap_seconds": 9000.0}], "low_disk_events": 0}

    timeline = build_master_timeline(entries, hb_audit)

    assert [row["timeline_seq"] for row in timeline] == [1, 2, 3]
    assert [row["ledger_seq"] for row in timeline] == [1, 2, None]
    assert [row["record_type"] for row in timeline] == [
        "INGEST_SEAL",
        "QUARANTINE_RECORD",
        "HEARTBEAT_AUDIT_ALERT",
    ]


def test_export_master_bundle_writes_0440_manifest_and_keeps_vault_unmutated(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    out_root = tmp_path / "exports"
    entries = _sample_chain()
    ledger_path, sidecar_path = _seed_master_vault(vault_dir, entries)
    before_ledger = ledger_path.read_bytes()
    before_sidecar = sidecar_path.read_bytes()

    # Seed one clean initial heartbeat so audit runs against real history + new heartbeat
    t_prev = (datetime.now(timezone.utc) - timedelta(minutes=30)).strftime("%Y-%m-%dT%H:%M:%SZ")
    _write_heartbeats(
        vault_dir,
        [{"event_type": "SYSTEM_HEALTH", "date_utc": t_prev, "monotonic_ns": 1, "disk_free_mb": 4096}],
    )

    cfg = MasterConfig(vault_dir=vault_dir, output_root=out_root, min_disk_free_mb=0)
    summary = export_master_bundle(cfg, bundle_name="bundle-master-001")

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_exported_count"] == 1
    assert summary["head_sha256"] == entries[-1]["entry_sha256"]
    assert summary["license_spdx"] == "MIT OR Apache-2.0"

    # Vault ledger & sidecar must remain unmutated
    assert ledger_path.read_bytes() == before_ledger
    assert sidecar_path.read_bytes() == before_sidecar

    bundle_dir = out_root / "bundle-master-001"
    expected_files = [
        "quarantine_records.jsonl",
        "master_timeline.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        target = bundle_dir / name
        assert target.is_file()
        assert stat.S_IMODE(target.stat().st_mode) == 0o440

    manifest_lines = (bundle_dir / "MANIFEST.sha256").read_text(encoding="utf-8").splitlines()
    assert len(manifest_lines) == 4
    for line in manifest_lines:
        digest, filename = line.split("  ", maxsplit=1)
        assert canonical_sha256((bundle_dir / filename).read_bytes()) == digest

    timeline_rows = [
        json.loads(line)
        for line in (bundle_dir / "master_timeline.jsonl").read_text(encoding="utf-8").splitlines()
    ]
    assert [r["record_type"] for r in timeline_rows] == [
        "INGEST_SEAL",
        "CHECKPOINT_ANCHOR",
        "KEY_ROLLOVER",
        "QUARANTINE_RECORD",
    ]


def test_export_master_bundle_blocks_quiesce_lock_and_fails_closed(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    out_root = tmp_path / "exports"
    _seed_master_vault(vault_dir, _sample_chain())
    (vault_dir / ".SABBATH_QUIESCE").write_text("quiesced\n", encoding="utf-8")

    cfg = MasterConfig(vault_dir=vault_dir, output_root=out_root, min_disk_free_mb=0)
    with pytest.raises(RuntimeError, match="SABBATH_QUIESCE"):
        export_master_bundle(cfg, bundle_name="bundle-blocked")

    assert not (out_root / "bundle-blocked").exists()


@pytest.mark.skipif(os.name != "posix", reason="POSIX symlinks and mode bits only")
def test_verify_master_chain_rejects_symlink_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    real_vault = tmp_path / "real_vault"
    _seed_master_vault(real_vault, _sample_chain())
    vault_dir.mkdir(parents=True)
    os.symlink(real_vault / "LEDGER.jsonl", vault_dir / "LEDGER.jsonl")
    os.symlink(real_vault / "LEDGER.sha256", vault_dir / "LEDGER.sha256")

    cfg = MasterConfig(vault_dir=vault_dir, output_root=tmp_path / "exports")
    with pytest.raises(ValueError, match="Commandment II"):
        verify_master_chain(vault_dir, cfg)


def test_record_offline_heartbeat_enforces_disk_headroom(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    vault_dir.mkdir(parents=True)
    cfg = MasterConfig(
        vault_dir=vault_dir,
        output_root=tmp_path / "exports",
        min_disk_free_mb=10**12,  # impossible threshold to test fail-closed guard
    )
    with pytest.raises(RuntimeError, match="Commandment X"):
        record_offline_heartbeat(cfg)
#!/usr/bin/env python3
"""Unified offline Master Pipeline for adpbetty-one-way-vault.

Combines:
- Master Sets: Commandments I-X fail-closed checks & INV-01..INV-06 chain verification
- Global data monitoring pipeline ingestion (dedup, quiesce lock, zero-egress guard)
- Offline heartbeat recording & hourly gap/low-disk audit
- Global data vault timeline & read-only (0440) bundle export with MANIFEST.sha256
"""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import shutil
import time
from dataclasses import dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

GENESIS_HASH = "0" * 64
ALLOWED_RECORD_TYPES = {
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
}

MASTER_COMMANDMENTS: dict[str, str] = {
    "I": "Manifest authority & cryptographic sidecar required",
    "II": "No symlinks or shadow clones inside vault/export paths",
    "III": "Allowlisted record types & schema invariants only",
    "IV": "Quiesce lock (.SABBATH_QUIESCE) respected before sealing",
    "V": "Strict parent_sha256 lineage (INV-01..INV-06)",
    "VI": "Append-only / WORM-compatible storage discipline",
    "VII": "Zero-egress / offline-only enforcement",
    "VIII": "License & provenance metadata retained on sealed artifacts",
    "IX": "Hash-chained integrity & 0440 read-only exports",
    "X": "Disk/resource headroom checked before writes",
}


@dataclass(frozen=True)
class MasterConfig:
    vault_dir: Path = Path("/var/lib/adpbetty-vault")
    output_root: Path = Path("/var/lib/adpbetty-vault/exports")
    min_disk_free_mb: int = 512
    heartbeat_max_gap_seconds: int = 7200  # 2h tolerance over 1h timer
    license_spdx: str = "MIT OR Apache-2.0"


def canonical_sha256(payload: bytes) -> str:
    return hashlib.sha256(payload).hexdigest()


def canonical_json_bytes(obj: dict[str, Any]) -> bytes:
    return (json.dumps(obj, sort_keys=True, separators=(",", ":")) + "\n").encode("utf-8")


def _reject_symlinks(paths: list[Path]) -> None:
    for p in paths:
        if p.exists() and p.is_symlink():
            raise ValueError(f"Commandment II violation: symlink forbidden at {p}")


def verify_master_chain(vault_dir: Path, cfg: MasterConfig) -> dict[str, Any]:
    """Fail-closed verification of LEDGER.jsonl, LEDGER.sha256, and INV-01..INV-06."""
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"
    quiesce_lock = vault_dir / ".SABBATH_QUIESCE"

    _reject_symlinks([vault_dir, ledger_path, sidecar_path, quiesce_lock])
    if quiesce_lock.exists():
        raise RuntimeError("Commandment IV active: .SABBATH_QUIESCE lock present")
    if not ledger_path.is_file() or not sidecar_path.is_file():
        raise FileNotFoundError("Commandment I violation: missing LEDGER.jsonl or LEDGER.sha256")

    raw_ledger = ledger_path.read_bytes()
    sidecar = json.loads(sidecar_path.read_text(encoding="utf-8"))
    actual_digest = canonical_sha256(raw_ledger)
    if sidecar.get("ledger_sha256") != actual_digest:
        raise ValueError("INV-05/06 failure: LEDGER.sha256 mismatch")

    entries: list[dict[str, Any]] = []
    prev_hash = GENESIS_HASH
    expected_seq = 1
    seen_ids: set[str] = set()

    for line_no, raw_line in enumerate(raw_ledger.splitlines(), start=1):
        if not raw_line.strip():
            continue
        entry = json.loads(raw_line.decode("utf-8"))
        seq = entry.get("seq")
        rec_type = entry.get("record_type")
        parent_hash = entry.get("parent_sha256")
        entry_hash = entry.get("entry_sha256")

        if seq != expected_seq:
            raise ValueError(f"INV-02 failure at line {line_no}: expected seq {expected_seq}, got {seq}")
        if rec_type not in ALLOWED_RECORD_TYPES:
            raise ValueError(f"Commandment III/INV-01 failure: disallowed record_type {rec_type}")
        if parent_hash != prev_hash:
            raise ValueError(f"INV-03 failure at seq {seq}: broken parent_sha256")

        body = {k: v for k, v in entry.items() if k != "entry_sha256"}
        computed_hash = canonical_sha256(json.dumps(body, sort_keys=True).encode("utf-8"))
        if entry_hash != computed_hash:
            raise ValueError(f"INV-04 failure at seq {seq}: entry_sha256 mismatch")

        dedup_key = str(entry.get("event_id") or f"{rec_type}:{seq}:{entry_hash}")
        if dedup_key in seen_ids:
            raise ValueError(f"Duplicate ledger key detected: {dedup_key}")
        seen_ids.add(dedup_key)

        entries.append(entry)
        prev_hash = entry_hash
        expected_seq += 1

    if sidecar.get("entry_count") not in (None, len(entries)):
        raise ValueError("INV-05 failure: sidecar entry_count mismatch")

    return {
        "entry_count": len(entries),
        "head_sha256": prev_hash,
        "ledger_sha256": actual_digest,
        "entries": entries,
    }


def record_offline_heartbeat(cfg: MasterConfig) -> dict[str, Any]:
    """Append a SYSTEM_HEALTH heartbeat with monotonic & UTC timestamps."""
    cfg.vault_dir.mkdir(parents=True, exist_ok=True)
    usage = shutil.disk_usage(cfg.vault_dir)
    free_mb = usage.free // (1024 * 1024)
    if free_mb < cfg.min_disk_free_mb:
        raise RuntimeError(f"Commandment X violation: low disk space ({free_mb} MB free)")

    ledger_path = cfg.vault_dir / "LEDGER.jsonl"
    sidecar_path = cfg.vault_dir / "LEDGER.sha256"
    record = {
        "event_type": "SYSTEM_HEALTH",
        "date_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "monotonic_ns": time.monotonic_ns(),
        "disk_free_mb": free_mb,
        "ledger_exists": ledger_path.is_file(),
        "ledger_size_bytes": ledger_path.stat().st_size if ledger_path.is_file() else 0,
        "sidecar_exists": sidecar_path.is_file(),
        "offline_mode": True,
    }

    hb_path = cfg.vault_dir / "heartbeat.jsonl"
    fd = os.open(hb_path, os.O_WRONLY | os.O_CREAT | os.O_APPEND, 0o640)
    try:
        os.write(fd, canonical_json_bytes(record))
        os.fsync(fd)
    finally:
        os.close(fd)
    return record


def audit_heartbeat_timeline(cfg: MasterConfig) -> dict[str, Any]:
    """Flag missing hourly gaps, clock regressions, or low-disk heartbeats."""
    hb_path = cfg.vault_dir / "heartbeat.jsonl"
    if not hb_path.is_file():
        return {"status": "MISSING", "gaps": [], "low_disk_events": 0, "count": 0}

    records: list[dict[str, Any]] = []
    for line in hb_path.read_text(encoding="utf-8").splitlines():
        if line.strip():
            records.append(json.loads(line))

    gaps: list[dict[str, Any]] = []
    low_disk = 0
    prev_dt: datetime | None = None
    prev_mono: int | None = None

    for idx, rec in enumerate(records):
        if int(rec.get("disk_free_mb", 0)) < cfg.min_disk_free_mb:
            low_disk += 1
        dt = datetime.fromisoformat(rec["date_utc"].replace("Z", "+00:00"))
        mono = int(rec.get("monotonic_ns", 0))
        if prev_dt is not None:
            delta_s = (dt - prev_dt).total_seconds()
            if delta_s > cfg.heartbeat_max_gap_seconds:
                gaps.append({"index": idx, "gap_seconds": delta_s, "at": rec["date_utc"]})
        if prev_mono is not None and mono < prev_mono:
            gaps.append({"index": idx, "clock_regression_ns": mono - prev_mono, "at": rec["date_utc"]})
        prev_dt, prev_mono = dt, mono

    status = "OK" if not gaps and low_disk == 0 else "ALERT"
    return {"status": status, "count": len(records), "gaps": gaps, "low_disk_events": low_disk}


def build_master_timeline(entries: list[dict[str, Any]], hb_audit: dict[str, Any]) -> list[dict[str, Any]]:
    """Build a chronological global vault timeline across all master record types."""
    timeline: list[dict[str, Any]] = []
    for idx, entry in enumerate(entries, start=1):
        timeline.append(
            {
                "timeline_seq": idx,
                "ledger_seq": entry.get("seq"),
                "record_type": entry.get("record_type"),
                "date_utc": entry.get("date_utc"),
                "entry_sha256": entry.get("entry_sha256"),
                "parent_sha256": entry.get("parent_sha256"),
            }
        )
    if hb_audit.get("status") != "OK":
        timeline.append(
            {
                "timeline_seq": len(timeline) + 1,
                "ledger_seq": None,
                "record_type": "HEARTBEAT_AUDIT_ALERT",
                "date_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
                "details": hb_audit,
            }
        )
    return timeline


def export_master_bundle(cfg: MasterConfig, bundle_name: str | None = None) -> dict[str, Any]:
    """Export verified master pipeline artifacts into a read-only (0440) bundle."""
    chain = verify_master_chain(cfg.vault_dir, cfg)
    hb_record = record_offline_heartbeat(cfg)
    hb_audit = audit_heartbeat_timeline(cfg)

    entries = chain["entries"]
    quarantine_records = [e for e in entries if e.get("record_type") == "QUARANTINE_RECORD"]
    timeline = build_master_timeline(entries, hb_audit)

    stamp = bundle_name or datetime.now(timezone.utc).strftime("bundle-%Y%m%dT%H%M%SZ")
    out_dir = cfg.output_root / stamp
    out_dir.mkdir(parents=True, exist_ok=False)

    sidecar_snapshot = (cfg.vault_dir / "LEDGER.sha256").read_bytes()
    summary = {
        "vault_dir": str(cfg.vault_dir),
        "license_spdx": cfg.license_spdx,
        "commandments_enforced": sorted(MASTER_COMMANDMENTS.keys()),
        "total_ledger_entries": len(entries),
        "quarantine_exported_count": len(quarantine_records),
        "head_sha256": chain["head_sha256"],
        "vault_sidecar_sha256": canonical_sha256(sidecar_snapshot),
        "heartbeat_latest": hb_record,
        "heartbeat_audit": hb_audit,
    }

    artifacts: dict[str, bytes] = {
        "quarantine_records.jsonl": b"".join(canonical_json_bytes(r) for r in quarantine_records),
        "master_timeline.jsonl": b"".join(canonical_json_bytes(t) for t in timeline),
        "summary.json": (json.dumps(summary, indent=2, sort_keys=True) + "\n").encode("utf-8"),
        "chain_sidecar.snapshot.json": sidecar_snapshot,
    }

    manifest_lines: list[str] = []
    for filename, content in artifacts.items():
        target = out_dir / filename
        target.write_bytes(content)
        manifest_lines.append(f"{canonical_sha256(content)}  {filename}")
        target.chmod(0o440)

    manifest_path = out_dir / "MANIFEST.sha256"
    manifest_path.write_bytes(("\n".join(manifest_lines) + "\n").encode("utf-8"))
    manifest_path.chmod(0o440)
    out_dir.chmod(0o550)
    return summary


def main() -> None:
    parser = argparse.ArgumentParser(description="adpBetty Master Offline Vault Pipeline")
    parser.add_argument("--vault-dir", type=Path, default=Path("/var/lib/adpbetty-vault"))
    parser.add_argument("--output-root", type=Path, default=Path("/var/lib/adpbetty-vault/exports"))
    parser.add_argument("--action", choices=["verify", "heartbeat", "audit", "export"], default="export")
    parser.add_argument("--bundle-name", type=str, default=None)
    args = parser.parse_args()

    cfg = MasterConfig(vault_dir=args.vault_dir, output_root=args.output_root)
    if args.action == "verify":
        result = verify_master_chain(cfg.vault_dir, cfg)
        result = {k: v for k, v in result.items() if k != "entries"}
    elif args.action == "heartbeat":
        result = record_offline_heartbeat(cfg)
    elif args.action == "audit":
        result = audit_heartbeat_timeline(cfg)
    else:
        result = export_master_bundle(cfg, bundle_name=args.bundle_name)
    print(json.dumps(result, indent=2, sort_keys=True))


if __name__ == "__main__":
    main()
Path.is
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
## /etc/audit/rules.d/99-adpbetty-vault.rules
## Clear existing rules and set a conservative buffer for offline stability
-D
-b 8192
-f 1

## 1. Protect the One-Way Vault & Ledger
-w /var/lib/adpbetty-vault/ -p wa -k adpbetty_vault_write
-w /var/lib/adpbetty-vault/LEDGER.jsonl -p wa -k adpbetty_ledger_tamper
-w /var/lib/adpbetty-vault/LEDGER.sha256 -p wa -k adpbetty_sidecar_tamper

## 2. Protect Sealing Code, Configs & Systemd Units
-w /etc/audit/rules.d/99-adpbetty-vault.rules -p wa -k adpbetty_audit_config
-w /etc/systemd/system/adpbetty-seal.service -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-seal.timer -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-heartbeat.service -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-heartbeat.timer -p wa -k adpbetty_systemd_tamper

## 3. Catch Attribute Stripping (chattr -a / -i) & Permission Changes
-a always,exit -F arch=b64 -S chmod,fchmod,fchmodat -F dir=/var/lib/adpbetty-vault -k adpbetty_perm_change
-a always,exit -F arch=b64 -S chown,fchown,fchownat -F dir=/var/lib/adpbetty-vault -k adpbetty_owner_change
-a always,exit -F arch=b64 -S ioctl -F a1=0x40046602 -k adpbetty_chattr_modify

## 4. Offline Physical / USB & Media Mounts
-w /media/ -p wa -k adpbetty_removable_media
-w /mnt/ -p wa -k adpbetty_removable_media
-a always,exit -F arch=b64 -S mount,umount2 -k adpbetty_mount_event

## 5. Privilege Escalation & Identity Files
-w /etc/passwd -p wa -k adpbetty_identity
-w /etc/shadow -p wa -k adpbetty_identity
-w /etc/sudoers -p wa -k adpbetty_sudoers
-w /etc/sudoers.d/ -p wa -k adpbetty_sudoers

## 6. Passive Local Canary (Optional — adjust path to your decoy file)
-w /var/lib/adpbetty-vault/.canary_credentials.env -p rwa -k adpbetty_canary_hit

## Make rules immutable until reboot (uncomment once verified)
#-e 2
sudo augenrules --load
sudo auditctl -l | grep adpbetty_
#!/usr/bin/env python3
"""Write a minimal offline health heartbeat for adpbetty-one-way-vault."""

import json
import os
import shutil
import time
from datetime import datetime, timezone
from pathlib import Path

VAULT_DIR = Path("/var/lib/adpbetty-vault")
HEARTBEAT_LOG = VAULT_DIR / "heartbeat.jsonl"
LEDGER_PATH = VAULT_DIR / "LEDGER.jsonl"
SIDECAR_PATH = VAULT_DIR / "LEDGER.sha256"

def main() -> None:
    usage = shutil.disk_usage(VAULT_DIR)
    record = {
        "event_type": "SYSTEM_HEALTH",
        "date_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "monotonic_ns": time.monotonic_ns(),
        "disk_free_mb": usage.free // (1024 * 1024),
        "ledger_exists": LEDGER_PATH.is_file(),
        "ledger_size_bytes": LEDGER_PATH.stat().st_size if LEDGER_PATH.is_file() else 0,
        "sidecar_exists": SIDECAR_PATH.is_file(),
    }

    line = json.dumps(record, sort_keys=True, separators=(",", ":")) + "\n"
    fd = os.open(HEARTBEAT_LOG, os.O_WRONLY | os.O_CREAT | os.O_APPEND, 0o640)
    try:
        os.write(fd, line.encode("utf-8"))
        os.fsync(fd)
    finally:
        os.close(fd)

if __name__ == "__main__":
    main()
sudo chmod 0750 /usr/local/bin/adpbetty-heartbeat.py
sudo chown root:adpbetty /usr/local/bin/adpbetty-heartbeat.py
sudo touch /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chown adpbetty:adpbetty /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chmod 0640 /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chattr +a /var/lib/adpbetty-vault/heartbeat.jsonl
[Unit]
Description=adpBetty Offline Vault Heartbeat
After=local-fs.target

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
ExecStart=/usr/bin/python3 /usr/local/bin/adpbetty-heartbeat.py

# Offline & Least-Privilege Hardening
PrivateNetwork=yes
PrivateTmp=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadOnlyPaths=/var/lib/adpbetty-vault
ReadWritePaths=/var/lib/adpbetty-vault/heartbeat.jsonl
RestrictAddressFamilies=none
LockPersonality=yes
MemoryDenyWriteExecute=yes
[Unit]
Description=Run adpBetty Offline Vault Heartbeat Every Hour

[Timer]
OnBootSec=2min
OnUnitActiveSec=1h
RandomizedDelaySec=1min
Persistent=true

[Install]
WantedBy=timers.target
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-heartbeat.timer
sudo systemctl start adpbetty-heartbeat.service
sudo tail -n 5 /var/lib/adpbetty-vault/heartbeat.jsonl
# Check recent auditd alerts for the vault
sudo ausearch -k adpbetty_ledger_tamper -k adpbetty_canary_hit -k adpbetty_chattr_modify --start recent

# Check the last 10 hourly heartbeats
sudo tail -n 10 /var/lib/adpbetty-vault/heartbeat.jsonl
Can I keep the ones you just sent me and add All the master sets to my one way in no way out adpBetty global data monitoring pipelines and global data vault timelines All in one code# Check recent auditd alerts for the vault
sudo ausearch -k adpbetty_ledger_tamper -k adpbetty_canary_hit -k adpbetty_chattr_modify --start recent

# Check the last 10 hourly heartbeats
sudo tail -n 10 /var/lib/adpbetty-vault/heartbeat.jsonl
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-heartbeat.timer
sudo systemctl start adpbetty-heartbeat.service
sudo tail -n 5 /var/lib/adpbetty-vault/heartbeat.jsonl
[Unit]
Description=Run adpBetty Offline Vault Heartbeat Every Hour

[Timer]
OnBootSec=2min
OnUnitActiveSec=1h
RandomizedDelaySec=1min
Persistent=true

[Install]
WantedBy=timers.target
[Unit]
Description=adpBetty Offline Vault Heartbeat
After=local-fs.target

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
ExecStart=/usr/bin/python3 /usr/local/bin/adpbetty-heartbeat.py

# Offline & Least-Privilege Hardening
PrivateNetwork=yes
PrivateTmp=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
ReadOnlyPaths=/var/lib/adpbetty-vault
ReadWritePaths=/var/lib/adpbetty-vault/heartbeat.jsonl
RestrictAddressFamilies=none
LockPersonality=yes
MemoryDenyWriteExecute=yes
sudo chmod 0750 /usr/local/bin/adpbetty-heartbeat.py
sudo chown root:adpbetty /usr/local/bin/adpbetty-heartbeat.py
sudo touch /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chown adpbetty:adpbetty /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chmod 0640 /var/lib/adpbetty-vault/heartbeat.jsonl
sudo chattr +a /var/lib/adpbetty-vault/heartbeat.jsonl
#!/usr/bin/env python3
"""Write a minimal offline health heartbeat for adpbetty-one-way-vault."""

import json
import os
import shutil
import time
from datetime import datetime, timezone
from pathlib import Path

VAULT_DIR = Path("/var/lib/adpbetty-vault")
HEARTBEAT_LOG = VAULT_DIR / "heartbeat.jsonl"
LEDGER_PATH = VAULT_DIR / "LEDGER.jsonl"
SIDECAR_PATH = VAULT_DIR / "LEDGER.sha256"

def main() -> None:
    usage = shutil.disk_usage(VAULT_DIR)
    record = {
        "event_type": "SYSTEM_HEALTH",
        "date_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "monotonic_ns": time.monotonic_ns(),
        "disk_free_mb": usage.free // (1024 * 1024),
        "ledger_exists": LEDGER_PATH.is_file(),
        "ledger_size_bytes": LEDGER_PATH.stat().st_size if LEDGER_PATH.is_file() else 0,
        "sidecar_exists": SIDECAR_PATH.is_file(),
    }

    line = json.dumps(record, sort_keys=True, separators=(",", ":")) + "\n"
    fd = os.open(HEARTBEAT_LOG, os.O_WRONLY | os.O_CREAT | os.O_APPEND, 0o640)
    try:
        os.write(fd, line.encode("utf-8"))
        os.fsync(fd)
    finally:
        os.close(fd)

if __name__ == "__main__":
    main()
## /etc/audit/rules.d/99-adpbetty-vault.rules
## Clear existing rules and set a conservative buffer for offline stability
-D
-b 8192
-f 1

## 1. Protect the One-Way Vault & Ledger
-w /var/lib/adpbetty-vault/ -p wa -k adpbetty_vault_write
-w /var/lib/adpbetty-vault/LEDGER.jsonl -p wa -k adpbetty_ledger_tamper
-w /var/lib/adpbetty-vault/LEDGER.sha256 -p wa -k adpbetty_sidecar_tamper

## 2. Protect Sealing Code, Configs & Systemd Units
-w /etc/audit/rules.d/99-adpbetty-vault.rules -p wa -k adpbetty_audit_config
-w /etc/systemd/system/adpbetty-seal.service -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-seal.timer -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-heartbeat.service -p wa -k adpbetty_systemd_tamper
-w /etc/systemd/system/adpbetty-heartbeat.timer -p wa -k adpbetty_systemd_tamper

## 3. Catch Attribute Stripping (chattr -a / -i) & Permission Changes
-a always,exit -F arch=b64 -S chmod,fchmod,fchmodat -F dir=/var/lib/adpbetty-vault -k adpbetty_perm_change
-a always,exit -F arch=b64 -S chown,fchown,fchownat -F dir=/var/lib/adpbetty-vault -k adpbetty_owner_change
-a always,exit -F arch=b64 -S ioctl -F a1=0x40046602 -k adpbetty_chattr_modify

## 4. Offline Physical / USB & Media Mounts
-w /media/ -p wa -k adpbetty_removable_media
-w /mnt/ -p wa -k adpbetty_removable_media
-a always,exit -F arch=b64 -S mount,umount2 -k adpbetty_mount_event

## 5. Privilege Escalation & Identity Files
-w /etc/passwd -p wa -k adpbetty_identity
-w /etc/shadow -p wa -k adpbetty_identity
-w /etc/sudoers -p wa -k adpbetty_sudoers
-w /etc/sudoers.d/ -p wa -k adpbetty_sudoers

## 6. Passive Local Canary (Optional — adjust path to your decoy file)
-w /var/lib/adpbetty-vault/.canary_credentials.env -p rwa -k adpbetty_canary_hit

## Make rules immutable until reboot (uncomment once verified)
#-e 2
Is it possible to track everything legally securely and safely and cleanest Way without breaking any lawspath.is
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
path.is  quarantine-bundle-tests:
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
I want to rebuild everything to where if someone or a group of people try to breach my accounts and devices it will be reversed on them automatically id like to build everything with my one way in no way out adpBetty global data monitoring pipelines2026-12-1seal.pyset -euo pipefail

REPO_DIR="$(pwd)"
VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.bundle"
MANIFEST_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.sha256"
FILES=(
  "systemd/adpbetty-seal.service"
  "systemd/adpbetty-seal.timer"
  "src/adpbetty_seal.py"
  "tests/test_adpbetty.py"
)

pytest -v tests/test_adpbetty.py
if git -C "$REPO_DIR" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "$REPO_DIR" bundle create "$BUNDLE_OUT" --all
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT" && sha256sum "$BUNDLE_OUT" >> "$MANIFEST_OUT")
else
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT")
fi
sha256sum -c "$MANIFEST_OUT"
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"

sudo chown -R adpbetty:adpbetty "$VAULT_DIR"
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
adpbetty.pyset -euo pipefail

sudo chown -R adpbetty:adpbetty /var/lib/adpbetty-vault
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
set -euo pipefail

REPO_DIR="$(pwd)"
VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.bundle"
MANIFEST_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.sha256"
FILES=(
  "systemd/adpbetty-seal.service"
  "systemd/adpbetty-seal.timer"
  "src/adpbetty_seal.py"
  "tests/test_adpbetty.py"
)

# 1. Verify tests and manifest (create bundle if inside a Git repo)
pytest -v tests/test_adpbetty.py
if git -C "$REPO_DIR" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "$REPO_DIR" bundle create "$BUNDLE_OUT" --all
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT" && sha256sum "$BUNDLE_OUT" >> "$MANIFEST_OUT")
else
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT")
fi
sha256sum -c "$MANIFEST_OUT"
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"

# 2. Install units, fix vault ownership, and start the scheduled verifier
sudo chown -R adpbetty:adpbetty "$VAULT_DIR"
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

# 3. Verify unit syntax, schedule, and initial run
systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
Confirm everything 
seal.py
2026-12-1
adpbetty.py
noset -euo pipefail

REPO_DIR="$(pwd)"
VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.bundle"
MANIFEST_OUT="${VAULT_DIR}/adpbetty-one-way-vault-2026-12-19.sha256"
FILES=(
  "systemd/adpbetty-seal.service"
  "systemd/adpbetty-seal.timer"
  "src/adpbetty_seal.py"
  "tests/test_adpbetty.py"
)

# 1. Verify tests and manifest (create bundle if inside a Git repo)
pytest -v tests/test_adpbetty.py
if git -C "$REPO_DIR" rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  git -C "$REPO_DIR" bundle create "$BUNDLE_OUT" --all
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT" && sha256sum "$BUNDLE_OUT" >> "$MANIFEST_OUT")
else
  (cd "$REPO_DIR" && sha256sum "${FILES[@]}" > "$MANIFEST_OUT")
fi
sha256sum -c "$MANIFEST_OUT"
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"

# 2. Install units, fix vault ownership, and start the scheduled verifier
sudo chown -R adpbetty:adpbetty "$VAULT_DIR"
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

# 3. Verify unit syntax, schedule, and initial run
systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
set -euo pipefail

sudo chown -R adpbetty:adpbetty /var/lib/adpbetty-vault
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now adpbetty-seal.timer

systemd-analyze verify /etc/systemd/system/adpbetty-seal.service /etc/systemd/system/adpbetty-seal.timer
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
[Unit]
Description=adpBetty One-Way Vault Append-Only Sealing Service
Documentation=file:///opt/adpbetty-one-way-vault/README.md
After=local-fs.target
RequiresMountsFor=/var/lib/adpbetty-vault

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
WorkingDirectory=/opt/adpbetty-one-way-vault

# Command to validate, seal, and atomically update LEDGER.jsonl + LEDGER.sha256
ExecStart=/usr/bin/python3 -m src.adpbetty_seal \
    --ledger /var/lib/adpbetty-vault/LEDGER.jsonl \
    --sidecar /var/lib/adpbetty-vault/LEDGER.sha256 \
    --schema /opt/adpbetty-one-way-vault/schemas/ledger_entry.schema.json \
    --policy /opt/adpbetty-one-way-vault/policy.yaml

# Strict offline network isolation
PrivateNetwork=yes
RestrictAddressFamilies=AF_UNIX
IPAddressDeny=any

# Filesystem & privilege hardening
NoNewPrivileges=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectSystem=strict
ProtectHome=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictNamespaces=yes
RestrictSUIDSGID=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
SystemCallArchitectures=native

# Explicit read/write boundaries
ReadOnlyPaths=/opt/adpbetty-one-way-vault
ReadWritePaths=/var/lib/adpbetty-vault
UMask=0027

# Logging
StandardOutput=journal
StandardError=journal
SyslogIdentifier=adpbetty-seal

[Install]
WantedBy=multi-user.target
import hashlib
import json
from pathlib import Path
from typing import Any

import pytest
import yaml
from jsonschema import Draft202012Validator

REPO_ROOT = Path(__file__).resolve().parent.parent
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

GENESIS_PARENT = "0" * 64
ALLOWED_EVENT_TYPES = {
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
}


def compute_entry_sha256(entry_without_hash: dict[str, Any]) -> str:
    """Compute canonical SHA-256 hash for a ledger entry excluding entry_sha256."""
    canonical = json.dumps(
        entry_without_hash,
        sort_keys=True,
        separators=(",", ":"),
        ensure_ascii=True,
    ).encode("utf-8")
    return hashlib.sha256(canonical).hexdigest()


def make_entry(
    seq: int,
    parent_sha256: str,
    event_type: str,
    payload_data: dict[str, Any],
    date_utc: str = "2026-12-19T20:00:00Z",
) -> dict[str, Any]:
    """Construct a valid LEDGER.jsonl entry with a computed entry_sha256."""
    body = {
        "seq": seq,
        "date_utc": date_utc,
        "parent_sha256": parent_sha256,
        "event_type": event_type,
        "payload": payload_data,
    }
    body["entry_sha256"] = compute_entry_sha256(body)
    return body


def verify_ledger_chain(entries: list[dict[str, Any]]) -> None:
    """Validate sequence order, parent_sha256 links, and entry_sha256 digests."""
    expected_parent = GENESIS_PARENT
    for idx, entry in enumerate(entries, start=1):
        assert entry["seq"] == idx, f"Expected seq {idx}, got {entry['seq']}"
        assert (
            entry["parent_sha256"] == expected_parent
        ), f"Broken chain at seq {idx}: parent mismatch"

        body = {k: v for k, v in entry.items() if k != "entry_sha256"}
        recomputed = compute_entry_sha256(body)
        assert (
            entry["entry_sha256"] == recomputed
        ), f"Hash mismatch at seq {idx}: tampered entry"

        expected_parent = entry["entry_sha256"]


def write_sidecar(ledger_path: Path, sidecar_path: Path) -> str:
    """Atomically write LEDGER.sha256 sidecar using a temp file rename."""
    digest = hashlib.sha256(ledger_path.read_bytes()).hexdigest()
    tmp_path = sidecar_path.with_suffix(".sha256.tmp")
    try:
        tmp_path.write_text(f"{digest}  {ledger_path.name}\n", encoding="utf-8")
        tmp_path.replace(sidecar_path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return digest


def test_policy_invariants_present() -> None:
    """Verify policy.yaml exists and defines INV-01 through INV-06."""
    if not POLICY_PATH.exists():
        pytest.skip("policy.yaml not found in test working directory")
    policy = yaml.safe_load(POLICY_PATH.read_text(encoding="utf-8"))
    raw = json.dumps(policy)
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in raw, f"Missing invariant {inv} in policy.yaml"
    assert (
        "Brandy-lynn-snyder-studio" not in raw
    ), "Vault policy must remain isolated from Brandy-lynn-snyder-studio"


@pytest.mark.parametrize("event_type", sorted(ALLOWED_EVENT_TYPES))
def test_schema_accepts_all_valid_event_types(event_type: str) -> None:
    """Validate Draft 2020-12 schema accepts each allowed event type."""
    if not SCHEMA_PATH.exists():
        pytest.skip("schemas/ledger_entry.schema.json not found")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = Draft202012Validator(schema)

    entry = make_entry(
        seq=1,
        parent_sha256=GENESIS_PARENT,
        event_type=event_type,
        payload_data={"artifact_id": "test-001", "status": "verified"},
    )
    errors = list(validator.iter_errors(entry))
    assert not errors, f"Schema validation failed for {event_type}: {errors}"


def test_ledger_chain_valid_and_detects_tampering(tmp_path: Path) -> None:
    """Ensure valid hash chain passes and tampered parent/entry hashes fail."""
    e1 = make_entry(1, GENESIS_PARENT, "INGEST_SEAL", {"sha256": "a" * 64})
    e2 = make_entry(2, e1["entry_sha256"], "CHECKPOINT_ANCHOR", {"anchor": "local-01"})
    e3 = make_entry(3, e2["entry_sha256"], "KEY_ROLLOVER", {"key_id": "k-2026-12"})
    e4 = make_entry(4, e3["entry_sha256"], "QUARANTINE_RECORD", {"reason": "bad_sig"})

    chain = [e1, e2, e3, e4]
    verify_ledger_chain(chain)

    # Tamper with parent_sha256
    bad_parent = [e1, {**e2, "parent_sha256": "f" * 64}]
    with pytest.raises(AssertionError, match="parent mismatch"):
        verify_ledger_chain(bad_parent)

    # Tamper with payload without updating entry_sha256
    bad_payload = [e1, {**e2, "payload": {"anchor": "tampered"}}]
    with pytest.raises(AssertionError, match="tampered entry"):
        verify_ledger_chain(bad_payload)

    # Verify sidecar creation & mismatch detection
    ledger_file = tmp_path / "LEDGER.jsonl"
    sidecar_file = tmp_path / "LEDGER.sha256"
    ledger_file.write_text(
        "\n".join(json.dumps(e) for e in chain) + "\n", encoding="utf-8"
    )
    expected_digest = write_sidecar(ledger_file, sidecar_file)
    assert sidecar_file.read_text(encoding="utf-8").startswith(expected_digest)
    assert not sidecar_file.with_suffix(".sha256.tmp").exists()

    # Corrupt ledger file and confirm digest mismatch
    ledger_file.write_text(ledger_file.read_text(encoding="utf-8") + "\n", encoding="utf-8")
    current_digest = hashlib.sha256(ledger_file.read_bytes()).hexdigest()
    recorded_digest = sidecar_file.read_text(encoding="utf-8").split()[0]
    assert current_digest != recorded_digest


def test_systemd_unit_enforces_offline_isolation() -> None:
    """Confirm adpbetty-seal.service enforces PrivateNetwork=yes."""
    unit_path = REPO_ROOT / "systemd" / "adpbetty-seal.service"
    if not unit_path.exists():
        pytest.skip("systemd/adpbetty-seal.service not found")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "NoNewPrivileges=yes" in content
    assert "ProtectSystem=strict" in content
# Run the test suite
pytest -v tests/test_adpbetty.py

# Validate systemd unit syntax offline (if systemd-analyze is installed)
systemd-analyze verify systemd/adpbetty-seal.service
#!/usr/bin/env python3
"""Append-only sealing and integrity verifier for adpBetty One-Way Vault."""

from __future__ import annotations

import argparse
import hashlib
import json
import os
import sys
import tempfile
from datetime import datetime, timezone
from pathlib import Path
from typing import Any

GENESIS_PARENT = "0" * 64
ALLOWED_EVENT_TYPES = {
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
}


class SealError(RuntimeError):
    """Raised when ledger validation, sealing, or sidecar updates fail."""


def canonical_sha256(obj: dict[str, Any]) -> str:
    """Compute canonical SHA-256 digest matching tests/test_adpbetty.py."""
    encoded = json.dumps(
        obj,
        sort_keys=True,
        separators=(",", ":"),
        ensure_ascii=True,
    ).encode("utf-8")
    return hashlib.sha256(encoded).hexdigest()


def compute_entry_sha256(entry_body: dict[str, Any]) -> str:
    """Compute entry_sha256 over the entry excluding entry_sha256."""
    body = {k: v for k, v in entry_body.items() if k != "entry_sha256"}
    return canonical_sha256(body)


def load_entries(ledger_path: Path) -> list[dict[str, Any]]:
    """Load non-empty JSONL entries from LEDGER.jsonl."""
    if not ledger_path.exists():
        return []
    entries: list[dict[str, Any]] = []
    with ledger_path.open("r", encoding="utf-8") as handle:
        for line_no, raw_line in enumerate(handle, start=1):
            line = raw_line.strip()
            if not line:
                continue
            try:
                item = json.loads(line)
            except json.JSONDecodeError as exc:
                raise SealError(f"Invalid JSON at line {line_no}: {exc}") from exc
            if not isinstance(item, dict):
                raise SealError(f"Ledger entry at line {line_no} must be an object")
            entries.append(item)
    return entries


def validate_schema(entry: dict[str, Any], schema_path: Path | None) -> None:
    """Validate an entry against Draft 2020-12 JSON Schema when provided."""
    if schema_path is None or not schema_path.exists():
        return
    try:
        from jsonschema import Draft202012Validator
    except ImportError as exc:
        raise SealError("jsonschema is required for schema validation") from exc

    schema = json.loads(schema_path.read_text(encoding="utf-8"))
    validator = Draft202012Validator(schema)
    errors = sorted(validator.iter_errors(entry), key=lambda err: list(err.path))
    if errors:
        details = "; ".join(err.message for err in errors)
        raise SealError(f"Schema validation failed: {details}")


def verify_chain(
    entries: list[dict[str, Any]],
    schema_path: Path | None = None,
) -> str:
    """Verify seq monotonicity, parent links, entry digests, and schema."""
    expected_parent = GENESIS_PARENT
    for expected_seq, entry in enumerate(entries, start=1):
        validate_schema(entry, schema_path)

        event_type = entry.get("event_type")
        if event_type not in ALLOWED_EVENT_TYPES:
            raise SealError(f"Disallowed event_type at seq {expected_seq}: {event_type}")

        seq = entry.get("seq")
        if seq != expected_seq:
            raise SealError(f"Sequence mismatch: expected {expected_seq}, got {seq}")

        parent = entry.get("parent_sha256")
        if parent != expected_parent:
            raise SealError(f"Broken hash chain at seq {expected_seq}: parent mismatch")

        recorded_hash = entry.get("entry_sha256")
        expected_hash = compute_entry_sha256(entry)
        if recorded_hash != expected_hash:
            raise SealError(f"Digest mismatch at seq {expected_seq}: tampered entry")

        expected_parent = expected_hash
    return expected_parent


def verify_sidecar(ledger_path: Path, sidecar_path: Path) -> None:
    """Verify LEDGER.sha256 matches LEDGER.jsonl if the sidecar exists."""
    if not ledger_path.exists() or not sidecar_path.exists():
        return
    parts = sidecar_path.read_text(encoding="utf-8").strip().split()
    if not parts:
        raise SealError(f"Sidecar file is empty: {sidecar_path}")
    recorded_digest = parts[0].lower()
    actual_digest = hashlib.sha256(ledger_path.read_bytes()).hexdigest().lower()
    if recorded_digest != actual_digest:
        raise SealError(
            f"Sidecar mismatch for {ledger_path}: expected {recorded_digest}, got {actual_digest}"
        )


def write_sidecar_atomic(ledger_path: Path, sidecar_path: Path) -> str:
    """Atomically write LEDGER.sha256 and clean up temp files on failure."""
    sidecar_path.parent.mkdir(parents=True, exist_ok=True)
    digest = hashlib.sha256(ledger_path.read_bytes()).hexdigest()
    content = f"{digest}  {ledger_path.name}\n".encode("utf-8")

    tmp_path: Path | None = None
    try:
        with tempfile.NamedTemporaryFile(
            mode="wb",
            dir=sidecar_path.parent,
            prefix=f".{sidecar_path.name}.",
            suffix=".tmp",
            delete=False,
        ) as tmp_file:
            tmp_path = Path(tmp_file.name)
            tmp_file.write(content)
            tmp_file.flush()
            os.fsync(tmp_file.fileno())
        os.replace(tmp_path, sidecar_path)
        tmp_path = None
    finally:
        if tmp_path is not None and tmp_path.exists():
            tmp_path.unlink(missing_ok=True)
    return digest


def append_entry(
    ledger_path: Path,
    sidecar_path: Path,
    event_type: str,
    payload: dict[str, Any],
    schema_path: Path | None = None,
) -> dict[str, Any]:
    """Validate existing chain, append one sealed entry, and update sidecar."""
    if event_type not in ALLOWED_EVENT_TYPES:
        raise SealError(f"Unsupported event_type: {event_type}")

    entries = load_entries(ledger_path)
    parent_sha256 = verify_chain(entries, schema_path=schema_path)
    verify_sidecar(ledger_path, sidecar_path)

    next_seq = len(entries) + 1
    entry: dict[str, Any] = {
        "seq": next_seq,
        "date_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "parent_sha256": parent_sha256,
        "event_type": event_type,
        "payload": payload,
    }
    entry["entry_sha256"] = compute_entry_sha256(entry)
    validate_schema(entry, schema_path)

    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    serialized = json.dumps(entry, sort_keys=True, separators=(",", ":")) + "\n"
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write(serialized)
        handle.flush()
        os.fsync(handle.fileno())

    write_sidecar_atomic(ledger_path, sidecar_path)
    return entry


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(
        description="Validate and seal entries in adpBetty One-Way Vault LEDGER.jsonl."
    )
    parser.add_argument("--ledger", type=Path, required=True)
    parser.add_argument("--sidecar", type=Path, required=True)
    parser.add_argument("--schema", type=Path, default=None)
    parser.add_argument("--policy", type=Path, default=None)
    parser.add_argument("--verify-only", action="store_true")
    parser.add_argument("--event-type", choices=sorted(ALLOWED_EVENT_TYPES))
    parser.add_argument("--payload-json", default=None)
    parser.add_argument("--payload-file", type=Path, default=None)
    return parser.parse_args(argv)


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    try:
        if args.policy is not None and not args.policy.exists():
            raise SealError(f"Policy file missing: {args.policy}")

        entries = load_entries(args.ledger)
        tip = verify_chain(entries, schema_path=args.schema)
        verify_sidecar(args.ledger, args.sidecar)

        if args.verify_only or args.event_type is None:
            if args.ledger.exists() and not args.sidecar.exists():
                write_sidecar_atomic(args.ledger, args.sidecar)
            print(f"VERIFIED entries={len(entries)} tip={tip}")
            return 0

        if args.payload_file is not None:
            payload = json.loads(args.payload_file.read_text(encoding="utf-8"))
        elif args.payload_json is not None:
            payload = json.loads(args.payload_json)
        else:
            raise SealError("--event-type requires --payload-json or --payload-file")

        if not isinstance(payload, dict):
            raise SealError("Payload must be a JSON object")

        sealed = append_entry(
            ledger_path=args.ledger,
            sidecar_path=args.sidecar,
            event_type=args.event_type,
            payload=payload,
            schema_path=args.schema,
        )
        print(f"SEALED seq={sealed['seq']} entry_sha256={sealed['entry_sha256']}")
        return 0
    except (SealError, json.JSONDecodeError, OSError) as exc:
        print(f"ERROR: {exc}", file=sys.stderr)
        return 1


if __name__ == "__main__":
    raise SystemExit(main())
[Unit]
Description=Scheduled Offline Integrity Verification for adpBetty One-Way Vault
Documentation=file:///opt/adpbetty-one-way-vault/README.md
Requires=adpbetty-seal.service

[Timer]
# Run every 6 hours with jitter to avoid thundering herds on storage mounts
OnBootSec=10m
OnUnitActiveSec=6h
RandomizedDelaySec=5m
AccuracySec=1m
Persistent=true
Unit=adpbetty-seal.service

[Install]
WantedBy=timers.target
# Copy unit files into place
sudo cp systemd/adpbetty-seal.service systemd/adpbetty-seal.timer /etc/systemd/system/
sudo systemctl daemon-reload

# Enable and start the timer (triggers initial verification per Persistent/OnBootSec)
sudo systemctl enable --now adpbetty-seal.timer

# Inspect timer schedule and last service exit status
systemctl list-timers --all adpbetty-seal.timer
journalctl -u adpbetty-seal.service -n 20 --no-pager
LEDGER.jsonl
python3 - <<'PY'
import hashlib
import json
import os
import tempfile
from pathlib import Path

GENESIS_PARENT = "0" * 64
OUT_DIR = Path("/var/lib/adpbetty-vault")
LEDGER_PATH = OUT_DIR / "LEDGER.jsonl"
SIDECAR_PATH = OUT_DIR / "LEDGER.sha256"

def canonical_sha256(obj: dict) -> str:
    raw = json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=True).encode("utf-8")
    return hashlib.sha256(raw).hexdigest()

seeds = [
    ("INGEST_SEAL", "2026-12-19T20:00:00Z", {"artifact_id": "vault-init-001", "sha256": "a" * 64}),
    ("CHECKPOINT_ANCHOR", "2026-12-19T20:05:00Z", {"anchor": "local-01", "status": "verified"}),
    ("KEY_ROLLOVER", "2026-12-19T20:10:00Z", {"key_id": "k-2026-12", "status": "verified"}),
    ("QUARANTINE_RECORD", "2026-12-19T20:15:00Z", {"artifact_id": "quar-001", "reason": "bad_sig"}),
]

parent = GENESIS_PARENT
lines = []
for seq, date_utc, payload in seeds:
    entry = {
        "seq": seq,
        "date_utc": date_utc,
        "parent_sha256": parent,
        "event_type": event_type if (event_type := seeds[seq - 1][0]) else "",
        "payload": payload,
    }
    entry["entry_sha256"] = canonical_sha256(entry)
    lines.append(json.dumps(entry, sort_keys=True, separators=(",", ":"), ensure_ascii=True))
    parent = entry["entry_sha256"]

OUT_DIR.mkdir(parents=True, exist_ok=True)
ledger_bytes = ("\n".join(lines) + "\n").encode("utf-8")

with tempfile.NamedTemporaryFile(mode="wb", dir=OUT_DIR, prefix=".LEDGER.jsonl.", suffix=".tmp", delete=False) as tf:
    tmp_ledger = Path(tf.name)
    tf.write(ledger_bytes)
    tf.flush()
    os.fsync(tf.fileno())
os.replace(tmp_ledger, LEDGER_PATH)

digest = hashlib.sha256(ledger_bytes).hexdigest()
sidecar_bytes = f"{digest}  {LEDGER_PATH.name}\n".encode("utf-8")
with tempfile.NamedTemporaryFile(mode="wb", dir=OUT_DIR, prefix=".LEDGER.sha256.", suffix=".tmp", delete=False) as tf:
    tmp_side = Path(tf.name)
    tf.write(sidecar_bytes)
    tf.flush()
    os.fsync(tf.fileno())
os.replace(tmp_side, SIDECAR_PATH)

print(f"Wrote {LEDGER_PATH} ({len(lines)} entries) and {SIDECAR_PATH} ({digest})")
PY
python3 -m src.adpbetty_seal \
    --ledger /var/lib/adpbetty-vault/LEDGER.jsonl \
    --sidecar /var/lib/adpbetty-vault/LEDGER.sha256 \
    --schema /opt/adpbetty-one-way-vault/schemas/ledger_entry.schema.json \
    --policy /opt/adpbetty-one-way-vault/policy.yaml \
    --verify-only

pytest -v tests/test_adpbetty.py
set -euo pipefail

REPO_DIR="$(pwd)"
BUNDLE_OUT="/var/lib/adpbetty-vault/adpbetty-one-way-vault-2026-12-19.bundle"
MANIFEST_OUT="/va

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
