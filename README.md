# Anonimizador de Datos v5

Herramienta de anonimización/seudonimización de datos que corre 100% en el navegador. No hay backend, no hay servidor al que se suban tus datos: todo el procesamiento ocurre en tu equipo.

**[Ver demo en vivo](https://TU-USUARIO.github.io/TU-REPO/)**

## Qué hace

Carga un archivo (CSV, TXT, XLSX, XLS, PDF o DOCX/DOC), detecta columnas con datos personales, te deja clasificarlas y aplicarles una técnica de anonimización, y genera:

- El archivo anonimizado (CSV o XLSX).
- Una clave de reversión cifrada para restaurar los datos originales si la necesitas.
- Un informe de anonimización alineado a la sección 7.8 de la Guía CNMH 2022 y la Ley 1581 de 2012 (Colombia).

## Características

- **Detección automática** de identificadores directos, indirectos y datos sensibles, por nombre de columna y por contenido (regex de email, teléfono, IP, fechas, cédula/NIT).
- **10 técnicas de anonimización**: hash SHA-256, enmascarado de email/teléfono, generalización de direcciones, redacción, nombres ficticios, rangos numéricos, truncado de fechas, entre otras.
- **Clave maestra (passphrase)**: sirve de salt para el hash y para cifrar con AES-GCM la clave de reversión. Nunca sale del navegador.
- **k-anonimato real**: calcula el tamaño de grupo mínimo al combinar columnas indirectas, antes y después de anonimizar, en vez de solo contar cuántas seleccionaste.
- **Procesamiento en Web Worker**: el hash y la transformación de filas corren en un hilo aparte, la pestaña no se congela con archivos grandes.
- **Plantillas de configuración**: guarda y reutiliza la clasificación de columnas para archivos con la misma estructura.
- **Restauración**: con el archivo anonimizado + la clave de reversión + la passphrase, recuperas los datos originales.

## Formatos soportados

| Formato | Lectura | Notas |
|---|---|---|
| CSV / TXT | Sí, sin conexión | Detecta separador `,` o `;` automáticamente |
| XLSX / XLS | Sí | Requiere cargar SheetJS la primera vez (CDN) |
| PDF | Sí | Solo PDFs con texto seleccionable, no escaneados. Requiere PDF.js |
| DOCX / DOC | Sí | Requiere Mammoth.js |

Solo CSV/TXT funcionan completamente sin conexión a internet. XLSX, PDF y DOCX necesitan descargar su librería de lectura la primera vez que se usan.

## Cómo usarlo

1. Abre el `index.html` (localmente con doble clic, o desde la demo en GitHub Pages).
2. Carga tu archivo.
3. Define una clave maestra (o genera una aleatoria) — la necesitas para hashear y para descifrar la clave de reversión después.
4. Revisa la clasificación automática de columnas, ajusta tipo y método si hace falta.
5. Ejecuta la anonimización.
6. Descarga el archivo anonimizado y la clave de reversión (cifrada) por separado.

## Seguridad

- Los datos nunca salen de tu navegador; no hay llamadas de red con tu información.
- La clave de reversión va cifrada con AES-GCM (derivada por PBKDF2 de tu passphrase, 150.000 iteraciones). Sin la passphrase, el archivo de clave es inútil.
- Guarda la passphrase y la clave de reversión en un lugar distinto al del archivo anonimizado — si viajan juntas, pierden el propósito.
- Este proceso es **seudonimización reversible**, no anonimización irreversible: mientras exista una clave de reversión, los datos son técnicamente recuperables por quien la tenga. Ten esto en cuenta para la calificación legal del tratamiento.

## Marco legal de referencia

Ley 1581 de 2012 (Colombia) y Guía CNMH/AGN 2022 para el tratamiento de datos personales. El informe generado (pestaña "Informe") sigue la estructura de la sección 7.8 de esa guía.

## Limitaciones conocidas

- El parseo de PDF/DOCX es heurístico (agrupa texto por posición o por tabulaciones): revisa las columnas detectadas antes de continuar.
- Solo procesa la primera hoja de archivos XLSX con múltiples hojas.
- El informe se genera para impresión/PDF vía el diálogo del navegador (`window.print()`), no como PDF nativo.

## Desarrollo local

Es un único archivo HTML sin dependencias de build. Para probarlo localmente basta con abrirlo en el navegador; para XLSX/PDF/DOCX necesitas conexión a internet la primera vez (cargan sus librerías desde CDN).

## Licencia

[Definir: MIT / uso interno / privado]
