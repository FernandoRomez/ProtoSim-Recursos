# ProtoSim-Recursos

Recursos de [ProtoSim](https://github.com/FernandoRomez/ProtoSim) que no caben
en git: la **biblioteca de componentes incluida** en la app.

## Releases

| Archivo | Qué es |
| --- | --- |
| `BibliotecaIncluida.bundle.zip` | La carpeta `Resources/BibliotecaIncluida.bundle` del repositorio de ProtoSim (zip sin comprimir; los archivos de dentro ya van en LZFSE). |
| `BibliotecaIncluida.bundle.zip.sha256` | Su SHA-256. |

Para ponerla en un clon de ProtoSim:

    tools/recursos/bajar-biblioteca.sh

## Contenido (v1, 2 de diciembre de 2026)

- 22 889 definiciones de componentes: 22 866 sacadas de las bibliotecas
  oficiales de KiCad (símbolos, huellas y modelos 3D) y 23 propias de ProtoSim.
- Modelos 3D: 15 094 de KiCad (`kicad-packages3D`) y 406 de origen no
  verificado. Ninguno de fabricante.
- Mallas teseladas, miniaturas y vistas físicas derivadas de lo anterior.

## Licencia

Ver `LICENSE`. Lo que deriva de las bibliotecas de KiCad se distribuye bajo
CC-BY-SA 4.0, como las originales.
