# Planta de gas Aguada Norte · gemelo digital (demo)

Demo interactiva del gemelo digital de una planta de tratamiento de gas y su yacimiento.
La vista aérea recorre las instalaciones sobre una imagen 4K; la versión 3D ofrece un modelo esquemático explorable.
Cada área incluye indicadores simulados en tiempo real y fichas de estado y detalle técnico de los equipos.

## Cómo ejecutar la demo

Abrí `index.html` en el navegador junto a la carpeta `img/`. Para servirla localmente:

```
python -m http.server 8765
```

y entrá a http://localhost:8765.

## Funciones principales

- **11 áreas** que representan el recorrido del gas:
  - área de pozos
  - recepción de gas y líquidos
  - separación primaria
  - tratamiento con aminas (CO₂)
  - deshidratación con TEG
  - ajuste del punto de rocío
  - compresión de gas para venta
  - medición fiscal y entrega a gasoducto
  - tratamiento de condensado
  - sistema de antorcha
  - energía y sala de control
- **38 equipos** con estado, índice de salud, indicadores simulados con tendencias, ficha técnica e historial.
- **Recorrido con cámara tipo dron** (botón ▶): vuelo automático con datos de grabación, altura, velocidad, rumbo y GPS; se detiene en los equipos con alertas.
- **Navegación**:
  - seleccionar un área o uno de los botones inferiores;
  - arrastrar para desplazarse y usar la rueda para acercar o alejar;
  - ← → para cambiar de área y Esc para volver;
  - minimapa arriba a la derecha.
- **Elementos animados**:
  - llama de antorcha animada con humo;
  - vapor en la regeneradora de aminas;
  - gases calientes y refracción sobre las chimeneas de las turbinas;
  - ventiladores girando;
  - sombras de nubes, balizas y polvo en suspensión.
- **Alta resolución**: la zona de la planta usa mosaicos con upscale ×2. El zoom se limita a la resolución real de la foto para que no se pixele.
- Se adapta a celular.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Versión actual: planta realista, cámara continua tipo dron |
| `version-3d.html` | Explorador 3D esquemático e interactivo de las áreas y sus equipos |
| `version-maqueta.html` | Versión anterior: estilo maqueta, una imagen por área |
| `version-petroleo.html` | Primera versión: yacimiento de petróleo |
| `img/planta/` | Foto aérea 4K, miniatura y mosaicos de alta resolución |
| `img/gas/`, `img/v1-petroleo/` | Imágenes de las versiones anteriores |

Los nombres, TAGs y valores son ficticios; no representan una instalación ni datos operativos reales.
