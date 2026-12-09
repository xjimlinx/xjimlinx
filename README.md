<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xjimlinx/xjimlinx/main/assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/xjimlinx/xjimlinx/main/assets/header-light.svg">
  <img alt="Xein systems terminal header" src="https://raw.githubusercontent.com/xjimlinx/xjimlinx/main/assets/header-dark.svg" width="100%">
</picture>

<p>
  <a href="https://en.nwpu.edu.cn">
    <img src="https://raw.githubusercontent.com/xjimlinx/xjimlinx/main/assets/npu-seal.png" width="20" height="20" valign="middle" alt="NPU">
  </a>
  &nbsp;<b>Northwestern Polytechnical University</b> · Xi'an
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="mailto:1021538027@qq.com">
    <img src="https://img.shields.io/badge/Email-1021538027%40qq.com-EA4335?style=flat-square&logo=maildotru&logoColor=white" valign="middle" alt="Email">
  </a>
  <img src="https://img.shields.io/github/followers/xjimlinx?style=flat-square&color=58A6FF&labelColor=0d1117" valign="middle" alt="Followers">
</p>

</div>

---

## 🧭 Systems Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xjimlinx/xjimlinx/main/assets/stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/xjimlinx/xjimlinx/main/assets/stack-light.svg">
  <img alt="Systems architecture stack" src="https://raw.githubusercontent.com/xjimlinx/xjimlinx/main/assets/stack-dark.svg" width="100%">
</picture>

---

## 📌 Selected Work

| Domain | Repositories |
| :--- | :--- |
| ⚡ **Virtualization** | **[hvisor](https://github.com/xjimlinx/hvisor)** (RK3588 · x86 Z270 · i.MX8MP) · **[hvisor-tool](https://github.com/xjimlinx/hvisor-tool)** · **[minihv-labs](https://github.com/xjimlinx/minihv-labs)** |
| 🦀 **OS & Storage** | **[NPUcore-Aspera](https://github.com/xjimlinx/NPUcore-Aspera)** (LoongArch / RISC-V Rust kernel) · **[ext4fs-tool](https://github.com/xjimlinx/ext4fs-tool)** (Pure-Rust ext2/3/4) |
| 🔧 **Boot & Kernel** | **[X-Boot](https://github.com/xjimlinx/X-Boot)** (U-Boot multi-OS bootloader) · **[MainlineLinux-OP8](https://github.com/xjimlinx/MainlineLinux-OP8)** · **[Fix-touchpad](https://github.com/xjimlinx/Fix-touchpad)** |
| 🧩 **EDA & Tools** | **[HiFpga](https://github.com/xjimlinx/HiFpga)** (Rust software FPGA & HiRISC-16) · **[omen-linux-hub](https://github.com/xjimlinx/omen-linux-hub)** · **[Conduit](https://github.com/Team-Aspera/Conduit)** |

<details>
<summary><b>Explore active <code>hvisor</code> &amp; embedded bring-up tracks (RK3588 · Z270 · i.MX8MP)</b></summary>

- **RK3588 (Orange Pi 5 Plus)** — Multi-zone `hvisor` integration, cross-VM real-time communication/scheduling & motor-safe U-Boot bring-up
- [`research/z270-shmnet-ivc`](https://github.com/xjimlinx/hvisor/tree/research/z270-shmnet-ivc) — Z270 x86_64 bare-metal bring-up, VT-d multi-DRHD, GPU/iGPU/NIC/USB passthrough & shared IVC layout
- [`feat/z270-zone1-virtio-blk-backend`](https://github.com/xjimlinx/hvisor/tree/feat/z270-zone1-virtio-blk-backend) · [`feat/z270-zone1-lifecycle`](https://github.com/xjimlinx/hvisor/tree/feat/z270-zone1-lifecycle) — Dual-Linux virtio backends & fail-closed zone teardown (paired with [`hvisor-tool`](https://github.com/xjimlinx/hvisor-tool/tree/feat/z270-zone1-lifecycle))
- [`forlinx-ok8mpc-hdmi-wifi`](https://github.com/xjimlinx/hvisor/tree/forlinx-ok8mpc-hdmi-wifi) — ARMv8 i.MX8MP GRUB EFI handoff, EL2 RAM map, HDMI, USB-C Host & SDIO WLAN
- [`hvisor-tool/mulchannel`](https://github.com/xjimlinx/hvisor-tool/tree/mulchannel) · [`sel4test/mulchannel`](https://github.com/xjimlinx/sel4test/tree/mulchannel) — Multi-channel inter-zone communication

</details>

---

## 📷 Preview

<table>
  <tr>
    <td align="center" width="52%">
      <a href="https://github.com/xjimlinx/X-Boot">
        <img src="https://raw.githubusercontent.com/xjimlinx/X-Boot/main/docs/images/menu.png" height="205" alt="X-Boot Menu UI">
        &nbsp;
        <img src="https://raw.githubusercontent.com/xjimlinx/X-Boot/main/docs/images/boot-chain.png" height="205" alt="X-Boot Boot Chain">
      </a>
      <br>
      <sub><b><a href="https://github.com/xjimlinx/X-Boot">X-Boot</a></b> · Framebuffer Menu UI &amp; SM8250 Multi-OS Boot Chain</sub>
    </td>
    <td align="center" width="48%">
      <a href="https://github.com/xjimlinx/HiFpga">
        <img src="https://raw.githubusercontent.com/xjimlinx/HiFpga/master/docs/images/alu-editor.png" height="205" alt="HiFPGA Editor">
      </a>
      <br>
      <sub><b><a href="https://github.com/xjimlinx/HiFpga">HiFPGA</a></b> · Software FPGA, Dynamic LUT Slots &amp; Live Waveform</sub>
    </td>
  </tr>
</table>

- **OP8 Boot Chain:** Keeps stock Qualcomm `XBL → ABL` intact — packages **U-Boot v2026.01** (`X-Boot`) as an A/B `boot.img` (with AVB footer), taking over via a pure-C framebuffer menu & USB console.
- **Multi-OS Architecture:** Decouples **Android** and **Mainline Linux (Arch ARM)** into independent FIT bundles (`kernel / ramdisk / dtb`) with embedded rescue fallback & persistent boot settings, and chainloads **Project Mu UEFI** (stopped-HCE UFS handoff into an isolated inner-GPT ESP) for native **Windows 11 on ARM** ([Design](https://github.com/xjimlinx/X-Boot/blob/main/docs/DESIGN.md) · [Independent Stores](https://github.com/xjimlinx/X-Boot/blob/main/docs/INDEPENDENT_STORES.md) · [Installed Windows Menu](https://github.com/xjimlinx/X-Boot/blob/main/docs/INSTALLED-WINDOWS-MENU-20261107.md)).

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=rust,c,cpp,py,bash,linux,cmake,vim,git&theme=dark" alt="Tech Stack">

<br><br>

![ARMv8](https://img.shields.io/badge/ARMv8-0091BD?style=flat-square&logo=arm&logoColor=white)
![RK3588](https://img.shields.io/badge/RK3588-0F6CBD?style=flat-square)
![RISC-V](https://img.shields.io/badge/RISC--V-283272?style=flat-square&logo=riscv&logoColor=white)
![LoongArch](https://img.shields.io/badge/LoongArch-C62828?style=flat-square)
![Hypervisor](https://img.shields.io/badge/hvisor%20%2F%20seL4-2EA043?style=flat-square)
![U-Boot](https://img.shields.io/badge/U--Boot-FF6F00?style=flat-square)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=flat-square&logo=qemu&logoColor=white)

<br><br>

<img src="https://streak-stats.demolab.com/?user=xjimlinx&theme=github-dark-blue&hide_border=true" alt="GitHub Streak">

</div>
