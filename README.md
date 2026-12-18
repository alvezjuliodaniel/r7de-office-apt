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

Desde r7de-office, con la clave privada en `GNUPGHOME` y su huella en
`FIRMA` (pasos completos en `docs/desarrollo.md` de r7de-office):

```sh
cd r7de-office
rm -rf target/debian && NATIVE=1 scripts/build-deb.sh
scripts/publicar-apt.sh ../r7de-office-apt
cd ../r7de-office-apt && git add -A && git commit -m "R7DE Office X.Y.Z" && git push
```

La parte privada de la clave actual (`7192…A2F2`) no está guardada: la
próxima publicación va con una clave nueva, keyring 2
(`KEYVERSION=2 scripts/build-keyring.sh` y `NUEVA_CLAVE=1
scripts/publicar-apt.sh … target/debian/*.deb`); después hay que poner acá
la huella nueva.

Licencia del software: MIT (ver
r7de-office).
