# MXC-LatticeOS (legacy WorkSpaces prototype)

This repository is a legacy Electron/Vue workspace and Docker Compose GUI fork. It is not the canonical CIN Lattice runtime or an operating system implementation.

## Integration status

- Kept independent from CIN-Core, Eve, and Oracle/STARFIELD.
- No identity, memory, device enrollment, authorization, or CoreMesh interfaces are present.
- The Electron 1.6.2 / Vue 2.2 / Node 4-era dependency stack is obsolete and must not be exposed to untrusted networks or used to handle secrets.
- The explicit Electron web-security disabling override was removed from `main.js`; this does not modernize the old Electron runtime.

Treat this repository as historical UI reference material until it is ported to a supported Electron release, its dependencies are upgraded, and its process/renderer boundary is reviewed.
