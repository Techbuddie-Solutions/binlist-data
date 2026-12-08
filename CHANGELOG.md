# Changelog

## 2026-12-08 — corrections file

- Added `corrections.csv` and taught `merge.py` to apply it after the merge.
- 223300 is now Bank of China, Mastercard debit, China (was blank), verified against the bank's own product page. Issue #5.
- The monthly workflow now commits directly when `bins.csv` changes; it had been failing since October because Actions could not open a pull request.

## 2026-09-03 — first merged release

- Merged iannuttall/binlist-data (343,063 BINs, Dec 2020, archived) with venelinkochev/bin-list-data (374,788 BINs, Feb 2025).
- 458,051 BINs after merge: 259,800 present in both, 114,988 only in the newer source, 83,263 only in the older.
- Conflict rule: newer source wins on a field-level disagreement; every such case is listed in `conflicts.csv`.
- Added `source` and `seen` provenance columns; normalised `type` to CREDIT / DEBIT / CHARGE CARD.
