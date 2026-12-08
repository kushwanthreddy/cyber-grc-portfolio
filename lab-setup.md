# Lab setup

- Date: 8 December 2026
- Host: MacBook Air (Apple Silicon)
- Hypervisor: UTM
- Guest: Ubuntu (ARM64)
- Restore point: clone of the powered-off, updated VM

## Problem I hit
Ran `sudo apt update` in the macOS Terminal and got
"command not found". apt belongs to Ubuntu, so the command
has to be run inside the VM.
