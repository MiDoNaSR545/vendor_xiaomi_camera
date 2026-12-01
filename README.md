# vendor_xiaomi_camera

Prebuilt stock MIUI Camera to include in custom ROM builds.

Extracted from lisa MIUI package (refer proprietary-files.txt for version).

### Supported devices
* Redmi Note 12 Pro 4G (sweet2)

### How to use?

1. Clone this repo to `vendor/xiaomi/camera`:
```
git clone -b 16 https://github.com/MiDoNaSR545/vendor_xiaomi_camera.git vendor/xiaomi/camera --single-branch
```

2. Inherit it from `device.mk` (or common `.mk`) in device tree:

```
# Camera
$(call inherit-product-if-exists, vendor/xiaomi/camera/sweet2-camera.mk)
```
