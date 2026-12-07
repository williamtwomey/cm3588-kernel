# 6.1.194-rk194 tree

rk193 merged with stable v6.1.194. Rebuild:

    # first the rk193 tree, as in ../rk193/README.md
    cd wt-rk2 && git checkout -b cm3588-rk194 cm3588-rk193
    git fetch stable tag v6.1.194 && git merge v6.1.194   # resolve as in 0000-*.remerge-diff
    cd .. && KDIR=wt-rk2 KSUFFIX=-rk194 ./build.sh

`git apply` takes the remerge-diff directly once the conflict markers carry the same
labels as in the diff (`<<<<<<< 369f2e5e4846 (...)` / `>>>>>>> 4560fa720c48 (Linux 6.1.194)`);
rewrite git's `HEAD` / `v6.1.194` labels to match first.

- 1061 commits, 2 conflicts, both in drivers Rockchip had already fixed its own way:
  - `gpio-rockchip`: Rockchip's per-version debounce math stays (GPIO v2 and v2.2+ divide
    differently). It already had the zero-rate check and the 64-bit arithmetic. Taken from
    stable: the guard that keeps a rounded period count of 0 from wrapping on the `- 1`.
  - `phy-rockchip-snps-pcie3`: Rockchip's whole file. Its SRAM init wait is already 20 ms,
    which is what stable's change brings to mainline's 500 us.
- No rk3588 DTS changes in .194, and the CM3588 resource.img comes out byte-identical to
  rk193's.
