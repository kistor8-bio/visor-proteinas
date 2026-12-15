# Changelog

## 1.2.4 — 2026-12-15 (estética)

### Cambiado (tercera tanda estética)
- Selector de idioma «EN | ES» en texto simple; botón de tema solo con icono de sol o luna (el texto queda como descripción emergente).
- Créditos en la barra lateral: «Por Cástor Rodríguez» / «By Cástor Rodríguez» y enlace a GitHub (kistor8-bio/visor-proteinas).

### Cambiado (solo presentación)
- Cabecera: logotipo de proteína en lugar del punto azul y hélice de ADN nueva con el color del tema.
- Icono de carpeta en «Seleccionar archivo» e icono de descarga propio en FASTA, CSV, JSON y modelo PDB (PNG conserva la cámara).
- Sin icono en «Cargar archivos y ejemplos» ni en «Análisis de la secuencia».
- El botón FASTA pide confirmación y muestra «Descargar archivo FASTA» al pasar el ratón.
- Atajos sin el prefijo «Teclado:».
- Las opciones de «Mostrar» que no aplican a la molécula se ven en gris (antes parecían activas).

## 1.2.3 — 2026-12-15 (prueba con 117 archivos de otros orígenes)

### Corregido
- **mmCIF con comentarios antes de `data_`** (p. ej. guardado con PyMOL): ya no se confunde con un PDB. Si falta `label_asym_id` se usa `auth_asym_id`, así no se juntan las cadenas.
- **Aminoácidos modificados** fuera de la lista habitual (p. ej. AIB, PH8): forman parte de la cadena con su residuo de origen (MODRES en PDB, `_pdbx_struct_mod_residue` / `_chem_comp` en mmCIF) o como X, en vez de mostrarse como ligandos que cortan la cadena. Los grupos terminales sin Cα (NH2, ACE…) siguen como ligandos.
- **GenBank/EMBL sin secuencia** (registros CONTIG/WGS/TSA): error claro en lugar de interpretar el texto del archivo como una secuencia.
- **GenBank, EMBL y UniProt con varios registros:** se leen todos y aparece el selector de secuencias, como en FASTA.

## 1.2.2 — 2026-12-15 (terminología, revisada por Cástor)

### Corregido
- Las hélices α y hebras β ya no se cuentan como «dominios»: son estructura secundaria. «Dominio» queda para las anotaciones del archivo.
- «Lámina β» por residuo pasa a «Hebra β»; «Coil / giro» a «Bucle / sin estructura regular (coil)»; en el Ramachandran, «Hélice α» y «Hélice α levógira».
- «Nucleótido (ADN/ARN)» pasa a «Ácido nucleico (ADN/ARN)»; «Cargas + / −» a «Básicos (K/R/H)» y «Ácidos (D/E)»; «Masa molecular (media)» a «Peso molecular».
- Coeficiente de extinción molar a 280 nm con Cys reducidas y con todas las Cys en cistinas, como ExPASy (antes solo el segundo).
- Motivos por patrón como sitios posibles: «Posible N-glicosilación (N-x-S/T, x≠P)», «Posible NLS (señal de localización nuclear)», «Dedo de zinc C2H2».
- «backbone» pasa a «esqueleto» en español; «ORF abierta» a «sin codón de parada»; «Método de estructura» a «Método experimental»; el tipo de entidad se traduce.
- Los posibles puentes de H ya no incluyen dos átomos unidos al mismo ion metálico (p. ej. N del hemo y His proximal con el Fe).
- Leyenda de aminoácidos con la clasificación de Lehninger: apolares alifáticos (G A P V L I M), aromáticos (F Y W), polares sin carga (S T C N Q), básicos (K R H) y ácidos (D E).
- README: «hidrofobicidad» en la interfaz es la hidropatía de Kyte-Doolittle (GRAVY).

## 1.2.1 — 2026-12-15 (revisión con archivos reales)

### Corregido
- **GenPept:** se lee la estructura secundaria del archivo (`SecStr` con `/sec_str_type`) en vez de predecirla, y los puentes `Bond bond(a,b)` con `/bond_type="disulfide"`.
- **GenBank/GenPept/EMBL/UniProt:** las localizaciones `order(...)` y `join(...)` se anotan tramo a tramo (antes se unían en un bloque del primero al último).
- **Exportar FASTA** de una estructura con varias cadenas: un registro por cadena (`>1AON_A chain A, 524 aa`).
- **Perfil de hidropatía** en estructuras con varias cadenas: la ventana no cruza de una cadena a otra (también en el informe CSV/JSON) y los tramos se indican como `cadena:número` del archivo.
- **Panel de selección:** los residuos vecinos y los posibles puentes de H usan la numeración del archivo (`H92`, o `B:H92` con varias cadenas).
- **pI y carga neta:** pKa de Bjellqvist (los de ExPASy ProtParam) y un extremo N y uno C por cadena; la masa suma un agua por cadena.
- **Informe CSV:** nombres de las propiedades en español, como el resto del archivo.

## 1.2.0 — 2026-12-15 (estética)

### Cambiado (solo presentación)
- Iconos SVG monocromos en lugar de emojis; fuentes Inter y JetBrains Mono (Google Fonts, con alternativas del sistema).
- Nuevas sombras, bordes, transiciones y barras de desplazamiento para tema claro y oscuro.
- Cabecera con estado del archivo en forma de píldora (cargado, cargando, error); barra lateral con iconos y pie con versión; diseño estrecho a partir de 900 px.
- Zona de carga con formatos en etiquetas y estilo al arrastrar; regla cada 10 residuos y color de letra según el fondo en la secuencia; tarjetas fisicoquímicas con acento por categoría y DOI enlazado.
- Visor 3D: panel de controles más compacto y translúcido, atajos en un botón aparte, tarjeta de estado vacío, panel de selección, aviso y barra de carga renovados.
- Perfil de hidropatía con bandas continuas por tramo.

## 1.1.0 — 2026-12-15

### Añadido
- **Minimapa de la secuencia** sobre la estructura primaria (hélices, láminas, dominios, puentes S-S y selección); clic o arrastrar para desplazarse.
- **Cadenas laterales en bolas y varillas** del residuo o ligando seleccionado y de los residuos a ≤ 5 Å, con posibles puentes de hidrógeno (N/O a ≤ 3,5 Å).
- **Perfil de hidropatía de Kyte-Doolittle** con ventana de 7, 9 o 19 aa y umbral +1,6.
- **Diagrama de Ramachandran** con regiones favorecidas aproximadas; los puntos seleccionan el residuo.
- **Informe CSV y JSON** con propiedades, composición y tabla por residuo.
- **Opacidad de la superficie** (15–100 %, por defecto 65 %).
- **Cancelar BLAST.**
- **Diseño para pantallas de menos de 850 px.**
- Al volver a «Estructura Primaria», la secuencia se centra en el residuo elegido en el 3D.

### Corregido
- El aviso superior ya no empuja la ventana principal fuera de la pantalla (altura con flexbox en lugar de `100vh`).
- `asciiOnly` usa escapes Unicode explícitos.
- Al desactivar un aminoácido de la leyenda vuelve el resaltado de la búsqueda activa, también en el 3D.
- Estructuras con varias cadenas: motivos y dominios se calculan cadena a cadena, y las anotaciones GFF3 se copian a las cadenas con la misma secuencia.
- Las medidas con un extremo en una cadena oculta se ocultan.
- BinaryCIF: las columnas con máscara ya no se copian enteras en memoria.

## 1.0.1 — 2026-12-15

### Corregido
- **Masa molecular:** se sumaba una molécula de agua por enlace de más (la insulina P01308 salía 13,92 kDa en vez de 11,98). Ahora es la masa media, como ExPASy ProtParam.
- **Carga neta a pH 7,4:** usa la misma curva de pKa que el punto isoeléctrico.
- **Seguridad:** el nombre del archivo se mostraba sin escapar en «Análisis de la secuencia» (XSS).
- **Privacidad:** la secuencia ya no se envía sola a RCSB PDB / UniProt al cargarla. Hay un botón «Buscar estructura en línea» y una casilla para buscar siempre.
- **Exportar PDB:** incluye todos los átomos de proteína y ligandos del archivo cargado (antes solo el esqueleto) y se descarga como `<nombre>_exportado.pdb`.
- **ADN/ARN:** aviso de cuántos nucleótidos no se muestran; un archivo solo de ácidos nucleicos da un error claro.
- **Favicon** incluido en la página (antes daba un error 404).

## 1.0.0 — 2026-12-15

Primera versión publicable.

### Añadido
- **Compartir y exportar:**
  - enlaces para compartir (`?pdb=`, `?uniprot=`, `?seq=` con color, vista, selección y cadenas ocultas);
  - exportación PNG en alta resolución, con fondo transparente opcional;
  - descarga del modelo en PDB (con HELIX/SHEET) y de la secuencia en FASTA.
- **Selección y medidas:**
  - selección por clic de residuos y ligandos, con vecinos a ≤ 8 Å, sincronizada con la secuencia;
  - foco en el ligando seleccionado;
  - medida de distancias y ángulos.
- **Búsqueda en la secuencia:** posiciones, rangos, `cadena:número`, secuencias y motivos PROSITE.
- **Cadenas y colores:**
  - selector de cadenas (aislar, ocultar o mostrar);
  - nuevos modos de color: cadena, hidrofobicidad, carga y pLDDT/B-factor, con leyenda.
- **Superficie molecular** (densidad gaussiana + surface nets).
- **RMN:** animación de los conjuntos de modelos.
- **Recientes y preferencias:** historial de recientes y preferencias recordadas.
- **Cargas largas:** progreso y cancelación.
- **Teclado y accesibilidad:** atajos de teclado (R, C, B, M, Esc) y mejoras de accesibilidad (pestañas ARIA, foco visible, regiones vivas).
- **Interfaz en inglés** (idioma por defecto) con selector `EN | ES` en la cabecera.
- **Modo claro por defecto** y botón de modo oscuro en la cabecera (se recuerda la elección). El fondo del visor 3D sigue al tema.
- **WebGL:** aviso si no está disponible y recuperación tras perder el contexto.
- **BLAST:** conexión con EMBL-EBI NCBI BLAST, con un campo para el email.
- **Licencias:** atribución CC BY 4.0 de AlphaFold DB, README y LICENSE.

### Cambiado
- Three.js se carga como módulo ES (`lib/three.module.min.js`). Si la página se abre con `file://`, se usa `lib/three.min.js`.
- Visor 3D optimizado para estructuras grandes:
  - instancing y geometría fusionada;
  - niveles de detalle (LOD);
  - selección analítica;
  - renderizado bajo demanda.

### Corregido
- Faltaba `parsePDBSecondaryStructure`.
- El botón BLAST no estaba conectado.
