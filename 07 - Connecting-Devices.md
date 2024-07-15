Device integrations are managed via [iot_devices](https://github.com/EternityForest/iot_devices), a Python framework for reusable device drivers.

Devices provide "data points" which are mapped to Kaithem Tagpoints, and all APIs of a device are handled through these.
They are configured via a flat list of config fields which kaithem maps to text boxes.