# Molecular Viewer — Visualizador Molecular de Proteínas

Visor web de proteínas en un único archivo (`index.html`) con análisis de la secuencia primaria y un visor 3D basado en [Three.js](https://threejs.org/). No necesita instalación ni servidor propio: los archivos que cargas se procesan en tu navegador.

*English version below.* La interfaz se abre en inglés y en modo claro. En la cabecera, el selector **EN | ES** cambia el idioma y el botón **Modo oscuro / Modo claro** cambia el tema; las dos elecciones se recuerdan.

<!-- Captura de pantalla: añade docs/screenshot.png y descomenta la línea siguiente -->
<!-- ![Captura del visor 3D](docs/screenshot.png) -->

## Funciones

- **Formatos de secuencia:** FASTA, GenBank/GenPept, EMBL, UniProt (.dat), texto plano, Clustal (.aln), MSF, GFF3.
- **Formatos de estructura:** PDB, mmCIF y BinaryCIF; también comprimidos con GZIP (`.gz`). Los conjuntos RMN se pueden animar modelo a modelo.
- **Carga por código:** pega un código PDB (`4HHB`) o una accesión UniProt (`P01308`, que carga el modelo de AlphaFold DB).
- **Análisis:** peso molecular, pI, carga neta, hidrofobicidad, coeficiente de extinción molar (con Cys reducidas y como cistinas), composición, puentes disulfuro, ORF para ADN/ARN y estructura secundaria (del archivo, calculada tipo DSSP o predicha).
- **Búsqueda en la secuencia:** posiciones (`45`, `25-30`, `A:45`), secuencias literales y motivos PROSITE (`N-{P}-[ST]`).
- **Minimapa de la secuencia:** barra a escala con hélices α, hebras β, dominios anotados en el archivo, puentes S-S y la selección; clic o arrastrar para desplazarse.
- **Gráficos:** perfil de hidropatía de Kyte-Doolittle (ventana 7, 9 o 19; umbral +1,6) y diagrama de Ramachandran (φ/ψ) para estructuras con esqueleto completo. Un clic en un punto selecciona el residuo.
- **Visor 3D:**
  - **Color por:** aminoácido, estructura secundaria, modificaciones, cadena, hidrofobicidad, carga, o pLDDT/B-factor.
  - **Representaciones:** superficie molecular, ligandos y puentes S-S.
  - **Cadenas:** mostrar, ocultar o aislar cadenas.
  - **Selección:** clic en un residuo o ligando para ver sus vecinos (Cα a ≤ 8 Å); la selección se sincroniza con la secuencia y, al volver a «Estructura Primaria», se centra en ella.
  - **Cadenas laterales:** el residuo o ligando seleccionado y los residuos con algún átomo a ≤ 5 Å se dibujan en bolas y varillas (colores CPK), con líneas discontinuas para posibles puentes de hidrógeno N/O a ≤ 3,5 Å.
  - **Superficie:** con control de opacidad (15–100 %).
  - **Medidas:** distancias y ángulos.
- **Informe:** propiedades, composición y tabla por residuo (estructura secundaria, hidropatía, φ/ψ) en CSV o JSON.
- **Exportar:** imagen PNG en alta resolución (con fondo transparente opcional), modelo PDB (con todos los átomos de proteína y ligandos del archivo original) y secuencia FASTA.
- **Solo proteínas:** el ADN y el ARN de un archivo no se dibujan; la página avisa de cuántos nucleótidos hay.
- **Compartir:** enlace con la estructura, el color, la vista y la selección (solo para estructuras cargadas por código y secuencias pegadas).
- **Otros:**
  - historial de recientes;
  - progreso y cancelación de cargas largas;
  - atajos de teclado;
  - interfaz en español e inglés;
  - aviso si no hay WebGL.
- **BLAST:** búsqueda en UniProtKB/Swiss-Prot a través del servicio NCBI BLAST del EMBL-EBI, con botón para cancelarla.
- **Pantallas estrechas:** por debajo de 850 px las pestañas pasan arriba y la zona de carga se apila en una columna.

**Sobre «hidrofobicidad»:** en la interfaz se llama así para que sea fácil de entender, pero el valor es la *hidropatía* de Kyte y Doolittle (1982): la media es el índice GRAVY y el perfil usa la misma escala. La leyenda de aminoácidos sigue la clasificación por cadena lateral a pH 7 de Lehninger (Nelson y Cox, *Principios de Bioquímica*, cap. 3).

### Atajos de teclado (pestaña 3D)

| Tecla | Acción |
|---|---|
| `R` | Reiniciar la vista |
| `C` | Centrar la cámara |
| `B` | Cambiar el fondo |
| `M` | Medir distancias |
| `Esc` | Cancelar la medida o limpiar la selección |

## Cómo usarlo

**GitHub Pages:** publica el repositorio con Pages (rama `main`, carpeta raíz) y abre la URL.

**En local:** sirve la carpeta con cualquier servidor estático, por ejemplo:

```powershell
npx serve .
```

o `python -m http.server`. Después abre `http://localhost:<puerto>/`.

Abrir `index.html` con doble clic (`file://`) también funciona: en ese caso se usa la versión clásica `lib/three.min.js`, que muestra un aviso de obsolescencia en la consola.

## Servicios externos y privacidad

La página solo se conecta a internet cuando tú lo pides:

| Servicio | Cuándo | Qué se envía |
|---|---|---|
| [RCSB PDB](https://www.rcsb.org/) | Cargar un código PDB, o pulsar «Buscar estructura en línea» | El código o la secuencia |
| [UniProt](https://www.uniprot.org/) / [AlphaFold DB](https://alphafold.ebi.ac.uk/) | Cargar una accesión UniProt, o pulsar «Buscar estructura en línea» | La accesión o la secuencia |
| [EMBL-EBI NCBI BLAST](https://www.ebi.ac.uk/jdispatcher/sss/ncbiblast) | Pulsar «Ejecutar BLAST» | La secuencia **y el email** que escribas (el EBI lo exige) |

- Los archivos locales no se suben a ningún sitio.
- Al cargar una secuencia sin estructura, la página **no** la envía a nadie: muestra un modelo aproximado y el botón «Buscar estructura en línea». La casilla «buscar siempre automáticamente» hace que se busque sola a partir de entonces (se guarda en `mv_prefs`). El ejemplo de la insulina busca su estructura directamente.
- El navegador guarda en `localStorage` el email de BLAST (`mv_blast_email`), las preferencias (`mv_prefs`) y los recientes (`mv_recent`). Los archivos de menos de 150 KB se guardan completos. El botón «Olvidar email» y «Borrar historial» los eliminan.

## Datos y licencias de terceros

- **Three.js r160** (`lib/`) — MIT.
- **AlphaFold DB** — modelos bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cita: Jumper *et al.*, Nature 2021; Varadi *et al.*, Nucleic Acids Res. 2024.
- **RCSB PDB** — datos de dominio público ([CC0 1.0](https://www.rcsb.org/pages/usage-policy)).
- **UniProt** — [CC BY 4.0](https://www.uniprot.org/help/license).
- **EMBL-EBI** — sujeto a sus [condiciones de uso](https://www.ebi.ac.uk/about/terms-of-use).

## Licencia

[MIT](LICENSE).

---

# English

A single-file (`index.html`) protein viewer with primary-sequence analysis and a [Three.js](https://threejs.org/) 3D viewer. There is nothing to install, and files you load are processed in your browser. The interface opens in English with a light theme. In the header, the **EN | ES** selector switches the language and the **Dark mode / Light mode** button switches the theme; both choices are remembered.

## Features

- **Sequence formats:** FASTA, GenBank/GenPept, EMBL, UniProt, plain text, Clustal, MSF, GFF3.
- **Structure formats:** PDB, mmCIF and BinaryCIF, optionally gzipped. NMR ensembles can be animated.
- **Load by ID:** PDB codes and UniProt accessions (AlphaFold DB models).
- **Sequence analysis:** physicochemical properties, disulfide bridges, ORFs and secondary structure.
- **Sequence search:** positions, literal sequences and PROSITE motifs.
- **Sequence minimap** and charts: Kyte-Doolittle hydropathy profile and Ramachandran plot.
- **Terminology:** the "Hydrophobicity" labels show Kyte-Doolittle hydropathy (GRAVY for the mean). The amino acid legend follows the side-chain classification at pH 7 in Lehninger (Nelson & Cox, *Principles of Biochemistry*, ch. 3).
- **Report export:** properties, composition and per-residue table as CSV or JSON.
- **3D viewer:**
  - **Colour by:** amino acid, secondary structure, modifications, chain, hydrophobicity, charge, or pLDDT/B-factor.
  - **Representations:** molecular surface, ligands and S-S bridges.
  - **Chains:** show, hide or isolate chains.
  - **Selection:** click a residue or ligand to see its neighbours (Cα within 8 Å); the selection is synced with the sequence.
  - **Measurements:** distances and angles.
  - **Side chains:** ball-and-stick view of the selection and residues within 5 Å, with possible hydrogen bonds.
  - **Surface opacity** slider.
- **Export:** PNG (optionally with a transparent background), PDB (all protein and ligand atoms of the original file) and FASTA.
- **Proteins only:** DNA and RNA in a file are not drawn; the page says how many nucleotides were skipped.
- **Sharing:** shareable links for structures loaded by ID and for pasted sequences.
- **Other:**
  - recent-files history;
  - progress and cancel for long loads;
  - keyboard shortcuts (R, C, B, M, Esc);
  - WebGL check.
- **BLAST:** searches against Swiss-Prot through EMBL-EBI.

## Running

- **GitHub Pages:** publish the repository with Pages.
- **Locally:** serve the folder with any static server (`npx serve .`, `python -m http.server`).
- **Double-click (`file://`):** also works, using the classic `lib/three.min.js` build.

## Privacy

- Network requests only happen when you ask for them:
  - RCSB PDB, UniProt and AlphaFold DB get the ID or sequence you look up.
  - EMBL-EBI BLAST gets the sequence **and the email address you type** (EBI requires it).
- Local files are never uploaded.
- A loaded sequence is **not** sent anywhere automatically: use the "Search structure online" button, or tick "always search automatically". The insulin example looks up its structure directly.
- `localStorage` keeps your BLAST email, preferences and recent items. Use "Forget email" and "Clear history" to remove them.

## Third-party data

- Three.js: MIT.
- AlphaFold DB models: CC BY 4.0 (Jumper *et al.* 2021; Varadi *et al.* 2024).
- RCSB PDB: CC0.
- UniProt: CC BY 4.0.

## License

[MIT](LICENSE).
