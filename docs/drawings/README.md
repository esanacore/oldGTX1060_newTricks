# Drawings

The plate for the GTX 1060 passthrough setup: one host, its two graphics cards, and the guest VM that keeps the second card, drawn in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md) and the README's "How It Works" diagram.

![Plate: a case holding two graphics cards; the lower card passes a gate into an inner box holding a gear and a stack of crates, with a drum below it; outside the case, a pair of sheets beside a balance, and a checklist](plate.svg)

A decorative plate. It is not a patent or a patent application.

This repository is the record of how one machine is configured, so the plate draws the arrangement as an apparatus, not an exploded view of the machine. Everything on it exists and is in use. It names no machines and shows no addresses.

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | The host machine, running KVM, QEMU, and libvirt |
| 12 | The host's own graphics card, on the current NVIDIA driver branch. Nothing in this repository touches it |
| 14 | The second graphics card, a GTX 1060, which the host's driver branch does not support |
| 16 | The binding that holds the second card for the guest: `vfio-pci` claims it at boot, with the IOMMU switched on (`configs/host/modprobe.d/vfio-gtx1060.conf`, `configs/host/grub-cmdline`, `docs/02-host-vfio-setup.md`) |
| 18 | The guest VM, with its own kernel and driver stack (`configs/vm/gtx1060-inference-domain.xml`, `docs/03-vm-provisioning.md`) |
| 20 | The guest's own NVIDIA driver, the 580.xx Legacy branch that still supports the card (`docs/04-guest-driver-docker-gpu.md`) |
| 22 | The containers: Docker with `nvidia-container-toolkit`, running the Ollama inference container and the Open WebUI chat page (`docs/COMMAND_REFERENCE.md`) |
| 24 | The guest's dedicated disk, a whole drive passed through raw, which also holds the models |
| 26 | The reference configs: the host's and the guest's settings as committed (`configs/`) |
| 28 | The drift balance: two scripts weigh the live machine against the reference configs (`scripts/check-host-config.sh`, `scripts/check-vm-config.sh`) |
| 30 | The end-to-end check: the guest sees the card, and a test container can use it (`scripts/verify-gpu-stack.sh`) |

Left off the plate: the host's own Ollama service on the first card, the guest's network, and the two unrelated incidents (`docs/05-incident-ollama-crashloop.md`, `docs/06-incident-wayland-gpu-hang.md`).

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, or renamed, edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```
