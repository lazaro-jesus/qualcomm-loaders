# qualcomm-loaders

Qualcomm Firehose programmers (`.mbn` / `.elf` / `.bin`) bundled by
[ALEJA Tool](https://github.com/lazaro-jesus/aleja-tool) for EDL (Emergency
Download) operations.

## Source and license

All 84 programmers come from the public
[bkerler/edl](https://github.com/bkerler/edl) Loaders collection and are
distributed under the **GNU General Public License v3** — see `LICENSE`.

If you redistribute these files, the GPLv3 obligations apply: keep this
notice and the license, and share the source of any modified version under
the same terms.

## Layout

Flat, at the repo root: one file per programmer, 84 files in total
(`<pkhash>_<...>_fhprg.*` plus a few named programmers such as
`prog_firehose_ddr.elf` and `strait_prog_firehose_lite.elf`).

ALEJA Tool downloads them from
`https://raw.githubusercontent.com/lazaro-jesus/qualcomm-loaders/main/<filename>`
with size + SHA-256 verification (see `src/qualcomm/loaders.rs` in the tool).

## Important

The SoC alone does **not** guarantee a match: the programmer must match the
device's pkhash. Using the wrong programmer will fail the Sahara handshake;
it does not brick the device by itself, but EDL operations (flash, erase)
are destructive — back up first.
