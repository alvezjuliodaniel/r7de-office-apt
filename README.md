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

Privado por ahora: apt no lo puede leer hasta que el repositorio sea público
y tenga GitHub Pages activado (Settings › Pages › rama `main`, carpeta `/`).
La dirección que instala el keyring ya es la de Pages.

## Instalar (cuando sea público)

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
7192 E386 A3D5 1AA8 EBC5  7F1C D556 A19D 78F1 A2F2
R7DE Office Repositorio, ed25519, solo firma, vence 2029-12-17
```

## Actualizar

Desde r7de-office, con la clave privada en el llavero:

```sh
scripts/build-deb.sh
FIRMA=7192E386A3D51AA8EBC57F1CD556A19D78F1A2F2 scripts/publicar-apt.sh ../r7de-office-apt
```

Después commit y push de este repositorio. Licencia del software: MIT (ver
r7de-office).
