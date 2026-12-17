# UniXNU-msm8998-common

Shared **Qualcomm Snapdragon 835 (`MSM8998` / Adreno 540)** SoC support repository for [UniXNU](https://unixnu.com/), following the official [SoC support layout](https://unixnu.com/porting/soc-support).

## Scope

- `soc.toml`: Format-2 SoC profile (`MSM8998`).
- `dts/msm8998.dtsi`: Shared 8-core Kryo 280 CPU topology (`cpu0`–`cpu7`, 19.2 MHz arch timer, PSCI 1.0), GIC, and SoC peripheral definitions.
- `configs/msm8998.config`: Shared kernel configuration fragment.
- `patches/xnu/`: Ordered SoC XNU patch series (`sheng-platform-power.patch`).
- `drivers/Adreno540/`: Adreno 540 (`A5xx`) kernel driver headers/sources, SMMU/PAS support, and `NativeAdrenoABI.h`.

## Usage from a device repository

Pin this repository in the board's `feeds.toml`:

```toml
[[source]]
name = "msm8998"
kind = "soc"
git = "https://github.com/DinnerABC/UniXNU-msm8998-common.git"
commit = "<40-character commit>"
```

Then include `soc:dts/msm8998.dtsi`, `soc:configs/msm8998.config`, and `soc:patches/xnu/series` in `board.toml`, and resolve from the `UniXNU` checkout:

```sh
./unixnu defconfig <device>_defconfig -D ../UniXNU-<device>
./unixnu fetch -D ../UniXNU-<device>
./unixnu status -D ../UniXNU-<device>
```

## Verified devices

- **OnePlus 5 (`cheeseburger`)** — [`DinnerABC/UniXNU-cheeseburger`](https://github.com/DinnerABC/UniXNU-cheeseburger): 8-core SMP, 4 GiB memory window, UFS APFS boot, and Adreno 540 GPU bring-up verified on hardware (iOS 16.7.16 `20H392` & iPadOS 17.7.11 `21H461`).

## References

- [UniXNU SoC support guide](https://unixnu.com/porting/soc-support)
- [UniXNU Device tree guide](https://unixnu.com/porting/device-tree)
- [`UniXNU/UniXNU-sm8550-common`](https://github.com/UniXNU/UniXNU-sm8550-common): Reference SoC repository
