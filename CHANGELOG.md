# Changelog

## 2026-12-21 — correction: IIN 57979500

- Added an eight-digit record for 57979500: registered to GHI-1Bank, United States, per an ISO Register of Card Issuer Identification Numbers extract dated 3 December 2026 supplied by the registrant with the registration authority's confirmation.
- The record names the registered institution only. Scheme, type and level are blank because none is confirmed.
- The six-digit record 579795 is unchanged. Total is now 458,052 rows.

## 2026-12-08 — stale issuer contacts removed

- Where the newer source names a different issuer for a BIN and gives no phone or website, the merge used to keep the older source's contact details, which belong to the previous issuer. Those are now left blank: 32,224 phone numbers and 31,396 websites across 34,732 rows.
- No issuer, scheme, type, level or country changed.

## 2026-12-08 — corrections file

- Added `corrections.csv` and taught `merge.py` to apply it after the merge.
- 223300 is now Bank of China, Mastercard debit, China (was blank), verified against the bank's own product page. Issue #5.
- The monthly workflow now commits directly when `bins.csv` changes; it had been failing since October because Actions could not open a pull request.

## 2026-09-03 — first merged release

- Merged iannuttall/binlist-data (343,063 BINs, Dec 2020, archived) with venelinkochev/bin-list-data (374,788 BINs, Feb 2025).
- 458,051 BINs after merge: 259,800 present in both, 114,988 only in the newer source, 83,263 only in the older.
- Conflict rule: newer source wins on a field-level disagreement; every such case is listed in `conflicts.csv`.
- Added `source` and `seen` provenance columns; normalised `type` to CREDIT / DEBIT / CHARGE CARD.
