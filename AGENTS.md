# AGENTS.md

Repositorio de contenido de la documentación de colofon, publicada en
https://colofon.madolell.com. Solo contenido: la plataforma clona el
repositorio, lo valida y lo publica. Nada se compila ni se ejecuta aquí.

## Skills de escritura

Antes de escribir, carga `colofon-documentation` y la skill de la carpeta que
vayas a tocar (`colofon-docs`, `colofon-catalog`, `colofon-diagrams`,
`colofon-styles`, `colofon-skills`).

## Reglas que no se rompen

- Las skills de escritura son de la plataforma: no se copian aquí ni se editan.
- Nunca un secreto, ni siquiera en un ejemplo.
- No se traducen los nombres del contrato (`title`, `catalog/`, `_type.yaml`).
- Toda página la muestra `menu.yaml`; ninguna en «Otros».
- Nada de código en el MDX: ni `import`, ni expresiones, ni un `<` suelto.
- No se inventa un dato: lo que falte va a `open_questions`.
- Se commitea solo cuando el propietario lo pide, con una frase sobre qué
  cambia y por qué.

## Este sitio

- Plataforma: https://colofon.madolell.com; repositorio de contenido
  `insanerask77/colofon-docs`; código de la plataforma en
  https://github.com/Nonetss/colofon.
- Qué documenta: colofon como plataforma y este sitio como instancia suya (el
  lector, el uso con agentes y cómo se escribe y publica el contenido).
- Las secciones son `sitio/` (qué es y cómo se lee), `usar/` (agentes y
  repositorios), `escribir/` (estructura, páginas y publicación) e
  `infraestructura/` (las cinco máquinas, la red privada y el proxy).
- Idioma del texto: español. Nombres de ficheros y rutas: minúsculas, dígitos
  y guiones.
- `doc.config.yaml` declara un solo campo de cabecera, `open_questions`, para
  lo que aún no se puede afirmar.
- El sitio no tiene catálogo. Sus cuatro diagramas viven en `diagrams/` y los
  muestran las páginas de `infraestructura/`; cuando haya catálogo, sus tipos
  se documentarán en `escribir/`.
- Los datos de despliegue (servidor, proxy, contenedores) viven fuera del
  repositorio: la sección `infraestructura/` los documenta, sin credenciales.
- Para publicar desde un agente: `list_files` y `read_files` para leer,
  `commit_files` para publicar, `sync` para forzar la sincronización.
