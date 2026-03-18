# Limine Bootloader

Bootloader moderno e minimalista com suporte a BIOS e UEFI.

## Arquivos

### BIOS/Legacy
| Arquivo | Uso |
|---------|-----|
| `limine-bios.sys` | Bootloader para MBR (instale no primeiro setor) |
| `limine-bios-hdd.bin` | Imagem BIOS para disco rígido |

### UEFI
| Arquivo | Uso |
|---------|-----|
| `BOOTX64.EFI` | Bootloader UEFI (copie para /EFI/BOOT/BOOTX64.EFI) |

---

## Instalação

### UEFI
```bash
# Copiar para partição ESP
mkdir -p /boot/EFI/BOOT/
cp uefi/BOOTX64.EFI /boot/EFI/BOOT/
```

### BIOS/Legacy
```bash
# Instalar no MBR
dd if=bios/limine-bios.sys of=/dev/sda bs=440 count=1 conv=notrunc
```

---

## Integração com Calamares

```python
def install_limine(boot_type, target):
    if boot_type == "uefi":
        # UEFI install
        esp = target  # ex: /boot/efi
        os.makedirs(f"{esp}/EFI/BOOT", exist_ok=True)
        shutil.copy("uefi/BOOTX64.EFI", f"{esp}/EFI/BOOT/")
    else:
        # BIOS install
        disk = target  # ex: /dev/sda
        with open(disk, "r+b") as f:
            with open("bios/limine-bios.sys", "rb") as boot:
                f.seek(0)
                f.write(boot.read(440))
```

---

## Créditos

- Limine: https://limine-bootloader.org/
- Repositório: https://codeberg.org/Limine/Limine
