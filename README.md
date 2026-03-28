# Limine Bootloader

Limine é um bootloader moderno e rápido com suporte a BIOS e UEFI.

## Suporte

| Recurso | Suportado |
|---------|-----------|
| UEFI | ✅ Sim |
| BIOS | ✅ Sim |
| Secure Boot | ✅ Sim |
| PXE | ✅ Sim |

## Arquiteturas

- **x86_64** - PCs modernos 64-bit
- **IA32** - PCs antigos 32-bit
- **AArch64** - ARM64
- **RISC-V** - RISC-V 64-bit

## Estrutura de Arquivos

```
/boot/limine/
├── BOOTX64.EFI        # Bootloader UEFI 64-bit
├── BOOTIA32.EFI       # Bootloader UEFI 32-bit
├── BOOTAA64.EFI       # Bootloader ARM64
├── limine             # Ferramenta de configuração
└── limine.sys        # Arquivo de configuração
```

## Instalação

### UEFI

1. Copie o binário para a partição EFI:
```bash
mkdir -p /boot/efi/EFI/limine
cp BOOTX64.EFI /boot/efi/EFI/limine/
```

2. Configure o boot:
```bash
efibootmgr --create --disk /dev/sda --part 1 --label "Limine" --loader "\\EFI\\limine\\BOOTX64.EFI"
```

### BIOS

```bash
# Instalar no MBR
dd if=limine.bin of=/dev/sda bs=440 count=1 conv=notrunc
```

## Configuração

Crie `/boot/limine.conf`:

```ini
TIMEOUT: 5

:Ubuntu
    PROTOCOL: linux
    KERNEL: /boot/vmlinuz
    INITRD: /boot/initrd.img
    CMDLINE: root=/dev/sda1 ro quiet

:Debian
    PROTOCOL: linux
    KERNEL: /boot/vmlinuz
    INITRD: /boot/initrd.img
    CMDLINE: root=/dev/sda1 ro
```

## Entradas de Boot de Exemplo

### Ubuntu
```ini
:Ubuntu
    PROTOCOL: linux
    KERNEL: /boot/vmlinuz-generic
    INITRD: /boot/initrd.img-generic
    CMDLINE: root=UUID=xxx ro quiet splash
```

### Fedora
```ini
:Fedora
    PROTOCOL: linux
    KERNEL: /boot/vmlinuz-$(uname -r)
    INITRD: /boot/initramfs-$(uname -r).img
    CMDLINE: root=UUID=xxx ro rhgb quiet
```

### Arch Linux
```ini
:Arch Linux
    PROTOCOL: linux
    KERNEL: /boot/vmlinuz-linux
    INITRD: /boot/initramfs-linux.img
    CMDLINE: root=/dev/sda2 rw
```

### Gentoo
```ini
:Gentoo
    PROTOCOL: linux
    KERNEL: /boot/vmlinuz-genkernel
    INITRD: /boot/initramfs-genkernel
    CMDLINE: root=/dev/sda3 ro
```

## Vantagens

- Boot muito rápido
- Suporte a BIOS e UEFI
- Suporte a Secure Boot
- Interface de texto moderna
- Suporte a PXE boot

## Limitações

- Configuração manual mais complexa
- Menos compatível que GRUB

---

**Versão**: 11.1.0  
**Licença**: BSD-2-Clause  
**Website**: https://limine.org/
