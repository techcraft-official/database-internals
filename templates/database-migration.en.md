# Database migration checklist

[Tiếng Việt](./database-migration.md)

Copy this sheet per run. Record the version, environment, date and reviewer. Check an item after saving the evidence.

- [ ] Record table size, write volume, database version and readers.
- [ ] Rehearse on a representative copy. Separate lock wait time from lock hold time.
- [ ] Confirm both app versions can read the expanded schema before switching writes.
- [ ] Backfill in batches with checkpoints. Interrupt and resume a batch, then check for duplicate and skipped rows.
- [ ] Set thresholds for replica lag and lock wait. Name the person who can pause the backfill.
- [ ] Check row counts, nulls and business invariants. Retire old columns only after all readers migrate and recovery has been rehearsed.

## Result

- Evidence ___
- Remaining risk ___
- Next action ___ · Owner ___ · Due ___
