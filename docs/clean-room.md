# The clean room for the GRX550 (FRITZ!Box 7590 AX v2)

The GRX550 support in this module was written from a clean-room record. `[CR 7590AX/A-0008]` means answer 8 of the record for
this box; in `hardware-grx550.md` a short `A-0008` means the same. The record is not published. Its facts are written out in
our own words in `docs/hardware-grx550.md`, each with its kind: from the vendor's GPL source, analysed, observed on the
box, or assumed.

- **Two AI sessions, one person.** The analysis side had the vendor's firmware, its GPL packages and the box, and wrote no code for
  this repository. The implementation side wrote the code from the record, this repository and public sources. Both were
  separate AI coding sessions (Claude), directed by one and the same person; they were not two people.
- **Limits.** The separation was organisational (same computer, same user account), not technical. On 2026-12-22 the analysis
  side compared identifiers of the vendor's programs and modules with all commits for this box and found none taken over. That
  finds copied names; it does not prove that the implementation is independent.
- **Elsewhere:** the kernel changes for this box in OpenWrt (device tree, clock gate) were made on the analysis side from the
  vendor's GPL source. They are not part of this repository.

The full description is `docs/clean-room-7590ax.md` in the openDECTcell repository.
