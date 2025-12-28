| Device | Codename | BT Chip | Classic BT HID | BLE HID | Status |
|--------|----------|---------|----------------|---------|--------|
| Kobo Clara 2E | goldfinch | Marvell | ✅ | ✅ | Fully tested |
| Kobo Libra 2 | io | Realtek RTL8723D | ✅ | ❌ | Fully tested |
| Clara BW/Colour | condor | MediaTek | ❓ | ❓ | Not yet tested |
| Libra Colour | monza | MediaTek | ❓ | ❓ | Not yet tested |
| Other Kobos | — | Varies | ⚠️ | ⚠️ | May work (auto-detection) |

### Controller Compatibility

| Controller | Protocol | Clara 2E | Libra 2 | Notes |
|------------|----------|----------|---------|-------|
| 8BitDo Micro | Classic BT (BR/EDR) | ✅ | ✅ | Recommended. Use keyboard mode. |
| 8BitDo Zero 2 | Classic BT (BR/EDR) | ✅ | ✅ | Use keyboard mode. |
| BOOD-202 | BLE only | ✅ | ❌ | See note below |
| Other BLE keyboards | BLE only | ✅ | ❌ | See note below |
| Most gaming controllers | Classic BT | ✅ | ✅ | May need button mapping |

### Important: BLE HID Limitation on Libra 2

The **Realtek RTL8723D** Bluetooth chip in Kobo Libra 2 has a firmware limitation: it does not support **BLE SMP (Security Manager Protocol)**, which is required for BLE HID devices.

**Symptoms:**
- Device connects and pairs successfully
- But no input events are received
- `dmesg` shows: `Bluetooth: SMP security requested but not available`

**Workaround:** Use Classic Bluetooth HID controllers (like 8BitDo) instead of BLE-only devices.

**How to tell if your controller uses BLE or Classic BT:**
- Run `bluetoothctl info <MAC>` after pairing
- BLE HID shows: `UUID: Human Interface Device (00001812-...)`
- Classic HID shows: `UUID: Human Interface Device (00001124-...)`