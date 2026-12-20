# Cryptographic Timestamp Proof — paper_l1-coarse-baum-connes-generalized-bost-conjectures (v1)

This document certifies the exact cryptographic SHA-256 fingerprint(s) of the artifact(s) listed below
at the stated UTC time(s), using zero-trust, independently verifiable third-party timestamping protocols.
Only 32-byte SHA-256 hashes left the author's workstation to obtain these proofs.

## Timestamp Status at a Glance
- **Certified Artifact / Version:** `paper_l1-coarse-baum-connes-generalized-bost-conjectures (v1)`
- **Proof Package Generated:** `2026-12-20 08:33:58 UTC`
- **Manifest (`SHA256SUMS.txt`) SHA-256:** `2ce426ae5554d7cc70a134d95b520cbee225b8c3aa61afb982f05539b9b1dff5`
- **RFC 3161 Trusted Timestamp (Instant UTC):** **VERIFIED — 2026-12-20 08:33:52 UTC** (signed by DigiCert, serial `0xE77FFFC41C9A497A0662C685C2AC5A10`; verified locally with OpenSSL against system CA root bundle)
- **OpenTimestamps (Bitcoin Blockchain):** **Pending Bitcoin confirmation — submitted 2026-12-20 08:33 UTC** (4 public Bitcoin calendar(s) committed; Bitcoin block inclusion typically completes in 1–2 hours; not yet Bitcoin-confirmed)

## Certified Files & Exact SHA-256 Fingerprints
| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `SHA256SUMS` | 415 | `ca5f6036cc38985c93071f9d3c7a1be674bbc1669a9e6339dde2dc175af94f77` |
| `l1_coarse_baum_connes_generalized_bost_conjectures_v1.pdf` | 542,564 | `dae0ff6019f084729a89a8fca55a00d699bd138d635767989705455c733c5bb0` |

## Cryptographic Proof Files in This Folder
- **RFC 3161 (`.tsr`):** `SHA256SUMS.txt.tsr` certifies `SHA256SUMS.txt` (SHA-256 `2ce426ae5554d7cc70a134d95b520cbee225b8c3aa61afb982f05539b9b1dff5`) at **`2026-12-20 08:33:52 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **RFC 3161 (`.tsr`):** `l1_coarse_baum_connes_generalized_bost_conjectures_v1.pdf.tsr` certifies `l1_coarse_baum_connes_generalized_bost_conjectures_v1.pdf` (SHA-256 `dae0ff6019f084729a89a8fca55a00d699bd138d635767989705455c733c5bb0`) at **`2026-12-20 08:33:52 UTC`** via DigiCert (`http://timestamp.digicert.com`), status: **VERIFIED**.
- **OpenTimestamps (`.ots`):** `SHA256SUMS.txt.ots` certifies `SHA256SUMS.txt` (SHA-256 `2ce426ae5554d7cc70a134d95b520cbee225b8c3aa61afb982f05539b9b1dff5`) — **Pending Bitcoin confirmation — submitted 2026-12-20 08:33 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).
- **OpenTimestamps (`.ots`):** `l1_coarse_baum_connes_generalized_bost_conjectures_v1.pdf.ots` certifies `l1_coarse_baum_connes_generalized_bost_conjectures_v1.pdf` (SHA-256 `dae0ff6019f084729a89a8fca55a00d699bd138d635767989705455c733c5bb0`) — **Pending Bitcoin confirmation — submitted 2026-12-20 08:33 UTC** (calendars: `https://alice.btc.calendar.opentimestamps.org`, `https://bob.btc.calendar.opentimestamps.org`, `https://btc.calendar.catallaxy.com`, `https://finney.calendar.eternitywall.com`).

## Public Links & Third-Party Web Archives
- **GitHub:** https://github.com/david44hello/paper_l1-coarse-baum-connes-generalized-bost-conjectures
- **Wayback Machine** (`https://github.com/david44hello/paper_l1-coarse-baum-connes-generalized-bost-conjectures`): `unavailable` (Best-effort ping did not complete within 6s (TimeoutError: The read operation timed out))
- **Software Heritage** (`https://github.com/david44hello/paper_l1-coarse-baum-connes-generalized-bost-conjectures`): `accepted` -> https://archive.softwareheritage.org/browse/origin/directory/?origin_url=https%3A%2F%2Fgithub.com%2Fdavid44hello%2Fpaper_l1-coarse-baum-connes-generalized-bost-conjectures (Save request status: accepted)

## How Anyone Can Independently Verify This Proof

1. **Check that the artifact files match the signed manifest:**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verify the OpenTimestamps Bitcoin proof (no installation required):**
   - Drag and drop `SHA256SUMS.txt` and `SHA256SUMS.txt.ots` onto **https://opentimestamps.org**
   - Or drag and drop `l1_coarse_baum_connes_generalized_bost_conjectures_v1.pdf` and `l1_coarse_baum_connes_generalized_bost_conjectures_v1.pdf.ots` directly onto **https://opentimestamps.org**
   - Or from the command line (`opentimestamps-client`):
     ```bash
     ots verify SHA256SUMS.txt.ots
     ```
3. **Verify the instant RFC 3161 UTC timestamp with standard OpenSSL:**
   ```bash
   openssl ts -verify -in SHA256SUMS.txt.tsr -data SHA256SUMS.txt -CAfile /etc/ssl/certs/ca-certificates.crt
   openssl ts -reply -in SHA256SUMS.txt.tsr -text
   ```
