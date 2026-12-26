# Intellivision photographs

Photographs received over Bluetooth. Tags describe visible subjects; the original image files are unchanged.

## Receiving over Bluetooth on persephone

On 2026-12-26, the paired phone **flakkir en interest** reported that photos were not sent. The computer was running BlueZ/obexd 5.82, but `bluetoothctl show` did not list **OBEX Object Push**. The obexd log reported that `evolution-source-registry.service` was unavailable. This matches a [BlueZ server-profile registration bug](https://github.com/bluez/bluez/issues/2315): the file-transfer service can fail to advertise during startup.

The verified temporary workaround was to stop the user's normal OBEX service and run obexd with the `irmc` and `pbap` plugins disabled:

```bash
systemctl --user stop obex.service
timeout 1200 /usr/libexec/bluetooth/obexd --nodetach --noplugin=irmc,pbap --auto-accept --root="$PWD/intellivision/images"
```

Run the commands from the repository root in the desktop user's session. Leave the second command running while sending; it stops after 20 minutes. `--auto-accept` accepts incoming Bluetooth push requests without prompting, and the root directory is the destination. Check `bluetoothctl show` for **OBEX Object Push** before sending from the phone. This configuration successfully received 16 photos. Afterward, restore the normal service with `systemctl --user start obex.service`. This is a temporary workaround, not a permanent system fix; disabling these plugins also disables their phonebook-related functionality for that receiver session.

| Photograph | Tags |
| --- | --- |
| [1798313554354.jpg](1798313554354.jpg) | open console, lower case, transformer, power board, wiring |
| [1798313609589.jpg](1798313609589.jpg) | motherboard, component side, integrated circuits, wiring, removed board |
| [1798313609606.jpg](1798313609606.jpg) | motherboard, component side, RF modulator, wiring, removed board |
| [1798313609618.jpg](1798313609618.jpg) | motherboard close-up, RF modulator, switch, components |
| [1798313609626.jpg](1798313609626.jpg) | motherboard close-up, switch, capacitor, RF modulator |
| [1798313609635.jpg](1798313609635.jpg) | lower case, transformer, power cable, cable routing |
| [1798313609643.jpg](1798313609643.jpg) | board underside, solder joints, lower case, transformer, wiring |
| [1798313609651.jpg](1798313609651.jpg) | power board, transformer, lower case, wiring |
| [1798313609658.jpg](1798313609658.jpg) | lower case, controller cable, wiring, mounting points |
| [1798313609664.jpg](1798313609664.jpg) | power board close-up, capacitors, heatsink, wiring |
| [1798313609671.jpg](1798313609671.jpg) | controller cable, connector board, wiring, shielding |
| [1798313609678.jpg](1798313609678.jpg) | controller cable, connector board, wiring, shielding close-up |
| [1798313609684.jpg](1798313609684.jpg) | power board close-up, capacitor, connector, shielding |
| [1798313609691.jpg](1798313609691.jpg) | open console, shielding, corrosion, power board, transformer, controllers |
| [1798313609698.jpg](1798313609698.jpg) | open console, shielding, corrosion, power board, transformer, controllers |
| [1798313609705.jpg](1798313609705.jpg) | assembled console, exterior, controllers, workbench |
| [1798314990876.jpg](1798314990876.jpg) | television, Intellicart title screen, colour bars, video output |
