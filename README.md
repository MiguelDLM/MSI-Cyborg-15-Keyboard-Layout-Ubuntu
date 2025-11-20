# MSI Cyborg 15 — Layout XKB personalizado

Este repositorio contiene un layout XKB personalizado que reproduce exactamente el grabado físico del teclado "MSI Cyborg 15".

Resumen rápido
- Nombre de fichero destino sugerido: `/usr/share/X11/xkb/symbols/msi_cyborg`
- Variant: `default` (el archivo define `xkb_symbols "default"`)

Instrucciones de instalación (seguras y reversibles)

1) Backups (muy recomendable)
```bash
sudo mkdir -p /var/backups/xkb-miteclado
sudo cp /usr/share/X11/xkb/symbols/msi_cyborg /var/backups/xkb-miteclado/msi_cyborg.bak 2>/dev/null || true
sudo cp /usr/share/X11/xkb/rules/evdev.xml /var/backups/xkb-miteclado/evdev.xml.bak
```

2) Copiar el layout al sistema (requiere `sudo`)
```bash
# Ejecuta este comando desde la raíz del repositorio, o sustituye la ruta
# por la ubicación real del archivo en tu sistema.
sudo cp ./layout_miteclado_pulido.xkb /usr/share/X11/xkb/symbols/msi_cyborg
sudo chmod 644 /usr/share/X11/xkb/symbols/msi_cyborg
```

3) (Opcional) Registrar el layout en `/usr/share/X11/xkb/rules/evdev.xml`
- Abre `evdev.xml` con `sudo nano /usr/share/X11/xkb/rules/evdev.xml` y dentro de `<layoutList>` pega el siguiente bloque (por ejemplo, después de la entrada `es`):

```xml
<layout>
  <configItem>
    <name>msi_cyborg</name>
    <shortDescription>ms</shortDescription>
    <description>Español - Teclado físico MSI Cyborg 15 (personalizado)</description>
    <languageList>
      <iso639Id>spa</iso639Id>
    </languageList>
  </configItem>
  <variantList>
    <variant>
      <configItem>
        <name>default</name>
        <description>Personalizado (según grabado físico)</description>
      </configItem>
    </variant>
  </variantList>
</layout>
```

Guarda y cierra.

4) Regenerar datos XKB y aplicar (o aplicar temporalmente)
```bash
# actualiza la base del sistema
sudo dpkg-reconfigure xkb-data

# aplicar inmediatamente (temporal para pruebas en sesión X)
setxkbmap -layout msi_cyborg -variant default
# o con xkbcomp si prefieres
xkbcomp /usr/share/X11/xkb/symbols/msi_cyborg $DISPLAY
```

5) Probar teclas
```bash
xev -event keyboard
# pulsa las teclas y comprueba 'keysym' en la salida
```

6) Reversión rápida
```bash
# restaurar evdev.xml
sudo cp /var/backups/xkb-miteclado/evdev.xml.bak /usr/share/X11/xkb/rules/evdev.xml
# restaurar symbol si hiciste backup
sudo cp /var/backups/xkb-miteclado/msi_cyborg.bak /usr/share/X11/xkb/symbols/msi_cyborg 2>/dev/null || sudo rm /usr/share/X11/xkb/symbols/msi_cyborg
sudo dpkg-reconfigure xkb-data
```

---

**Paquete .deb — instalación y compilación manual**

Este repositorio incluye un paquete preconstruido `msi-cyborg-xkb_1.0.0_all.deb` listo para instalar. El paquete ha sido probado manualmente en Ubuntu 24.04 LTS con servidor Xorg. Las instrucciones anteriores de copia manual permanecen disponibles para quien desee personalizar el layout antes de instalar.

- Instalar el paquete descargado/creado:
```bash
sudo dpkg -i msi-cyborg-xkb_1.0.0_all.deb
sudo apt-get -f install   # si hay dependencias pendientes
```

- Desinstalar / revertir el paquete:
```bash
sudo dpkg -r msi-cyborg-xkb
# si quieres eliminar el fichero instalado manualmente:
sudo rm -f /usr/share/X11/xkb/symbols/msi_cyborg
sudo dpkg-reconfigure xkb-data
```

- Compilar el `.deb` manualmente (desde la raíz del repositorio):
```bash
# preparar árbol de paquete
rm -rf debbuild
mkdir -p debbuild/usr/share/X11/xkb/symbols
mkdir -p debbuild/DEBIAN

# copiar el fichero .xkb (ajusta el nombre si lo renombraste)
cp cyborg_15_layout.xkb debbuild/usr/share/X11/xkb/symbols/msi_cyborg

# copiar los scripts/metadata (si existen en el repo)
cp -a debbuild/DEBIAN debbuild/DEBIAN || true

# establecer permisos y construir
chmod 644 debbuild/usr/share/X11/xkb/symbols/msi_cyborg
chmod 755 debbuild/DEBIAN/postinst debbuild/DEBIAN/prerm || true
dpkg-deb --build debbuild msi-cyborg-xkb_1.0.0_all.deb
```

- Editar el layout antes de empaquetar:
  - Modifica `cyborg_15_layout.xkb` (o `layout_miteclado_pulido.xkb` si prefieres) con el editor que uses.
  - Vuelve a ejecutar los pasos de compilación anteriores para crear un nuevo `.deb`.

**Notas y disclaimers**
- Probado en: **Ubuntu 24.04 LTS** (Xorg). Otros entornos o versiones pueden requerir pasos adicionales.
- El paquete instala un fichero en `/usr/share/X11/xkb/symbols/` — realiza un respaldo antes de instalar si ya existe una entrada con el mismo nombre.
- Estas instrucciones están dirigidas a usuarios que deseen personalizar su layout; si solo quieres usar el layout, instala el `.deb`.
