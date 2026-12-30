# Heckeroid OS — Coral Proprietary Vendor (`vendor/google/coral`)

Proprietary vendor blobs for the **Google Pixel 4 XL (`coral`)** on **Heckeroid OS** (LineageOS `lineage-24.0` / Android 17).

| Field | Value |
| :--- | :--- |
| **Device** | Google Pixel 4 XL (`coral`) |
| **Upstream Base** | [`TheMuppets/proprietary_vendor_google_coral`](https://github.com/TheMuppets/proprietary_vendor_google_coral) (`lineage-24.0`) |
| **Branch** | `lineage-24.0` |
| **Checkout Path** | `vendor/google/coral` |

---

## Contents

- `proprietary/` — Vendor binaries, APKs, libraries, and Face Unlock blobs
- `radio/` — 11 radio/firmware image files tracked with **Git LFS**
- `Android.bp`, `Android.mk`, `BoardConfigVendor.mk`, `coral-vendor.mk` — Soong/Make build definitions

---

## Git LFS

All 11 `radio/*` Git LFS objects are stored on GitHub LFS for this repository:

```
https://github.com/its-hecker/Heckeroid-Coral-Vendor.git/info/lfs
```

> [!WARNING]
> `.lfsconfig` in this repository currently still points to `https://lfs.undocumented.software/lfs/blobs.git/info/lfs` (inherited from upstream). If `git lfs pull` fails because that endpoint is unreachable, override the LFS URL locally or update `.lfsconfig` to point to GitHub LFS:
>
> ```bash
> git -C vendor/google/coral config lfs.url https://github.com/its-hecker/Heckeroid-Coral-Vendor.git/info/lfs
> git -C vendor/google/coral lfs pull
> ```

---

## Sync & Build

Synced automatically via [`Heckeroid-OS-Coral-Local-Manifest`](https://github.com/its-hecker/Heckeroid-OS-Coral-Local-Manifest) when using `repo init ... --git-lfs`. See [`Heckeroid-OS`](https://github.com/its-hecker/Heckeroid-OS) for full build instructions.

---

## Related Repositories

- [`Heckeroid-OS`](https://github.com/its-hecker/Heckeroid-OS) — Hub README, suite app, and product configuration
- [`Heckeroid-Coral-DT`](https://github.com/its-hecker/Heckeroid-Coral-DT) — Pixel 4 XL device tree
- [`Heckeroid-Floral-Kernel`](https://github.com/its-hecker/Heckeroid-Floral-Kernel) — `msm-4.14` kernel

---

## Credits

Based on [`TheMuppets/proprietary_vendor_google_coral`](https://github.com/TheMuppets/proprietary_vendor_google_coral). Proprietary binaries belong to their respective owners (Google / Qualcomm / OEMs).
