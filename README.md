# ot-lab

Artifacts and packet captures from a virtual OT (Operational Technology) security lab, shared for teaching and research.

Note - this repository contains only educational lab artifacts. It intentionally excludes any operational infrastructure. No device or firewall configurations, credentials, keys, or internal network details.

## Contents

- pcaps/attack-run.pcap - packet capture of a simulated attack run in the virtual OT lab.
- pcaps/s7-kill-chain.pcap - packet capture of an S7 (Siemens) attack kill chain in the virtual OT lab.

## Usage

Open a capture in Wireshark (https://www.wireshark.org), or inspect it from the command line:

```bash
tshark -r pcaps/s7-kill-chain.pcap
```

## License

Copyright 2026 Martin Scheu. Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). See the LICENSE file.

You are free to share and adapt this material for any purpose, provided you give appropriate credit. Suggested attribution - "OT Lab artifacts" by Martin Scheu, licensed under CC BY 4.0.
