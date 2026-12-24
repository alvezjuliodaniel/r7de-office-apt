# Repositorio apt de R7DE Office

Paquetes .deb de [R7DE Office](https://github.com/alvezjuliodaniel/r7de-office)
para Debian 13 (trixie), amd64. Guarda solo el árbol que lee apt (`dists/`,
`pool/`) y la clave pública; el código está en r7de-office. Es aparte del
repositorio de R7DE (r7de-apt) y se firma con otra clave.

| Paquete | Qué instala |
|---|---|
| `r7de-office` | R7DE Writer, Calc e Impress con cinta, sobre el motor de LibreOffice |
| `r7-pdf` | Visor y editor de PDF con cinta (R7DE lo usa como visor predeterminado si está) |
| `r7de-office-archive-keyring` | clave de este repositorio y el origen de apt |

## Estado

Público, servido con GitHub Pages desde `main`. Última publicación: R7DE
Office 0.2.2 (2026-12-24), keyring 2. `r7-pdf` sigue en 0.1.64.

## Instalar

```sh
curl -fsSLO https://alvezjuliodaniel.github.io/r7de-office-apt/r7de-office-archive-keyring.deb
sudo apt install ./r7de-office-archive-keyring.deb
sudo apt update
sudo apt install r7de-office r7-pdf
```

El keyring deja la clave en
`/usr/share/keyrings/r7de-office-archive-keyring.gpg` y el origen en
`/etc/apt/sources.list.d/r7de-office.sources` (suite `trixie`).

## Clave de firma

```
6D04 2105 85D9 22E6 6497  3667 9C1E E4C6 D16A 1541
R7DE Office Repositorio, ed25519, solo firma, vence 2029-12-23
```

## Actualizar

Desde r7de-office, con la clave privada en `GNUPGHOME` y su huella en
`FIRMA` (pasos completos en `docs/desarrollo.md` de r7de-office):

```sh
cd r7de-office
rm -rf target/debian && NATIVE=1 scripts/build-deb.sh
scripts/publicar-apt.sh ../r7de-office-apt
cd ../r7de-office-apt && git add -A && git commit -m "R7DE Office X.Y.Z" && git push
```

Desde el 2026-12-24 se firma con esta clave (keyring 2); la privada vive solo
en la máquina de Julio (`~/.r7de-office-gnupg`). Si tenías el keyring 1,
volvé a instalar `r7de-office-archive-keyring.deb` como en «Instalar».

Licencia del software: MIT (ver
r7de-office).
