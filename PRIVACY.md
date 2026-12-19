# Privacy verification

- The public payload is built using an explicit allowlist of generic firmware partitions from the active slot B, plus the stock logo.
- Device-specific partitions, full eMMC boot regions, all raw GPT images containing unique GUIDs, and collection logs are excluded.
- The 4 GiB `super-slot-b.img` contains the original logical-partition metadata structures and active-slot B extents. Unallocated storage and metadata padding are zero-filled.
- Active product, system, and vendor partition hashes were verified against signed AVB metadata with AOSP avbtool. The stock boot and DTBO hash descriptors and signed vbmeta blocks were also verified.
- Public payload files were searched for known identifiers from the private backup, including the device serial, hardware identifiers, eMMC CID, Wi-Fi/Bluetooth address candidates, and disk/partition GUIDs. The report records categories and findings, not the values of those identifiers.
- This is a practical verification covering known identifiers and the structure of the published firmware. It is not a claim that arbitrary undocumented vendor-specific data can be identified with mathematical certainty.
