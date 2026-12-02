# Optimizador Jurídico de Privacidad

Herramienta para preparar documentos con datos personales antes de analizarlos con inteligencia artificial, **sin que salgan de tu computadora**. Pensada para escritos y sentencias judiciales de cualquier fuero, pero útil para cualquier documento sensible.

Un solo archivo que se abre con doble clic en el navegador. No hay que instalar nada, no pide cuenta, no se conecta a internet y no usa ningún modelo de inteligencia artificial.

**[Usarla en línea](https://derechoconia.ar/optimizador-juridico-privacidad)** · **[Descargar el archivo](https://github.com/derechoconia/optimizador-juridico-privacidad/raw/main/optimizador-juridico-privacidad.html)** para usarla sin conexión

> **Avisos importantes**
>
> - **Proyecto personal, no institucional.** Es un desarrollo propio del autor. No es una herramienta oficial de ningún organismo, ni está avalada o revisada por ninguno.
> - **No es asesoramiento jurídico.** Usarla no reemplaza el criterio profesional. Quien la usa sigue siendo responsable del tratamiento de los datos, del secreto profesional y de las normas de su organización sobre el uso de inteligencia artificial.
> - **Seudonimiza, no anonimiza.** Reemplaza nombres y números por códigos, y con la tabla de equivalencias se puede volver atrás. Por eso el texto resultante sigue siendo un dato personal según la ley 25.326, y si contiene datos de salud, un dato sensible. Quedan datos indirectos (empleador, cargo, barrio, fechas) que, combinados, pueden identificar a una persona. Es una ayuda, no una garantía: **siempre hay que revisar el resultado antes de usarlo.**
> - **Sin garantía.** Se distribuye con licencia MIT, «tal cual», sin garantía de ningún tipo.

---

## Cómo se abre

Hay una sola versión y no necesita internet: los programas que usa (el lector de PDF, sus decodificadores de imágenes escaneadas y el OCR) están dentro del archivo, y la página le indica al navegador que bloquee cualquier conexión hacia afuera.

- **En línea:** desde [derechoconia.ar/optimizador-juridico-privacidad](https://derechoconia.ar/optimizador-juridico-privacidad). La página se descarga una vez (como en cualquier sitio, el servidor registra la visita) y después trabaja sola: los documentos no viajan a ningún lado.
- **Sin conexión:** descargá `optimizador-juridico-privacidad.html` (unos 9 MB) y abrilo con doble clic. Es la opción recomendada para expedientes reales, porque ni siquiera queda registro de que alguien abrió la página.

**Cómo comprobar que el archivo es el original.** Cada versión publicada lleva su «huella» (código SHA-256), que figura al final de este documento. En Windows, abrí una ventana de PowerShell en la carpeta del archivo y escribí `Get-FileHash optimizador-juridico-privacidad.html`. El código que aparece tiene que ser igual al publicado. Si alguien modificó el archivo, aunque sea una letra, el código cambia.

---

## Qué hace

1. **Toma varios PDF a la vez** y los une en un solo texto, en el orden que elijas.
2. **Selecciona las páginas necesarias** de cada documento (por ejemplo, `142-149, 234-256` de un expediente de 300 páginas).
3. **Lee hojas escaneadas** con reconocimiento de caracteres (OCR) en castellano, solo cuando hace falta, y limpia la numeración de renglones del margen y las letras de otro alfabeto que se cuelan en el texto. Si un PDF guarda las palabras de un renglón en desorden, las reordena según su posición en la hoja.
4. **Recorta lo que no aporta al análisis**: el encabezado del escrito (presentación del letrado y domicilios) y el CUIL de la firma electrónica, conservando nombre, fecha y hora.
5. **Identifica la causa con un número propio**, que reemplaza el nombre del archivo (donde suele estar la carátula) y rotula cada documento.
6. **Seudonimiza**: propone todo lo que puede ser un dato personal (nombres, DNI, CUIT/CUIL, CBU, teléfonos, correos, domicilios, expedientes) y deja elegir qué reemplazar, con opción de seleccionar o deseleccionar todo.
7. **Unifica a cada persona bajo un solo código** aunque aparezca escrita de distintas formas y en distinto orden («Pérez, Juan», «Juan Pérez», «PÉREZ JUAN») en distintos documentos.
8. **Restaura** los datos reales en la respuesta que devuelva un modelo, usando una tabla de equivalencias que queda en tu equipo.

---

## Cómo se usa

### Paso 1. Elegí los PDF

- **Antes de empezar, cambiá el nombre del PDF si lleva la carátula o el número de expediente.** El nombre del archivo es lo único que la herramienta no puede limpiar sola (ver «Número de causa propio»).
- Arrastrá uno o varios PDF al recuadro, o hacé clic para elegirlos. Se van sumando a una lista.
- Con **↑ ↓** cambiás el orden y con **✕** quitás un documento. Se convierten en ese orden, en un solo texto.
- Cada documento tiene su campo **Páginas**. Vacío toma el documento completo. Si no, escribí rangos separados por comas: `142-149, 234-256`. `9-` significa "de la 9 al final". Las páginas se cuentan dentro de cada PDF. Es el lugar para dejar afuera las páginas que no deben viajar, por ejemplo los estudios médicos concretos de una causa de ART.
- Opciones:
  - **OCR en las páginas sin texto**: para hojas escaneadas (activado).
  - **OCR en todas las páginas**: solo si el texto sale mal. Es más lento.
  - **Unir las líneas de cada párrafo**: mejor para pegar en un modelo (activado).
  - **Quitar la numeración de renglones del margen**: borra los números 1, 2, 3… que traen algunas hojas de escritos y que quedan pegados a las palabras ("principio1"). Solo quita números que siguen la secuencia de los renglones, así que no toca artículos, leyes ni fechas (activado).
- Además, la herramienta corrige siempre las letras cirílicas o griegas que se ven iguales a las latinas (una "Х" rusa en lugar de una "X"). Las generan algunos OCR, no se distinguen a simple vista e impedirían encontrar un nombre al seudonimizar. Si corrige alguna, lo avisa.
- **Firmas digitales** ("Digitally signed by… Date: …"): cuando son un recuadro aparte y no texto de la página, la herramienta las lee con OCR solo en ese recuadro y las agrega al final de la página como "Firma digital: …". Necesita el OCR activado; si está apagado, avisa en qué páginas hay una firma sin leer. Si la firma quedó "pegada" a la página (por ejemplo, porque el PDF se generó imprimiendo con "Microsoft Print to PDF"), la herramienta la encuentra dentro del OCR y relee esa zona ampliada. El ícono amarillo de "firma no verificada" suele tapar alguna letra o el día de la fecha, así que el aviso muestra la imagen recortada de la firma para verificarla de un vistazo. Cuando el sello de la firma es texto común de la página (según cómo se haya generado el PDF), sale en el texto y no hay recuadro que mostrar.
  - **Marcar el número de página**: agrega "## Página 142" para poder citar (activado).
- Tocá **Convertir**.

### Paso 2. Texto

- Aparece el texto, con la cantidad de palabras y una estimación de tokens.
- Se puede corregir a mano, copiar o descargar como .md.
- También se puede pegar directamente un texto acá, sin PDF, para seudonimizarlo en el paso 3.
- Si hubo páginas leídas con OCR, la herramienta avisa cuáles: conviene revisarlas, porque el OCR puede confundir letras, números y fechas.

### Paso 3. Seudonimizar

**Qué sacar del escrito**
- **Quitar el encabezado hasta «digo:»** (también reconoce «expone:», «manifiesta:», «solicita:»). Solo lo busca en la primera página de cada documento, para no llevarse páginas enteras. Conserva el título del escrito, por ejemplo «INTERPONE RECURSO DE QUEJA». Con varios documentos, recorta cada uno por separado y avisa cuál no tenía esa palabra.
- **Quitar el CUIL/CUIT de la firma electrónica.** Conserva el nombre del firmante, la fecha y la hora, que sirven para verificar la firma y controlar plazos.
- **Número de causa propio.** Reemplaza el nombre del archivo, que suele llevar la carátula. Cada documento queda rotulado «Causa Q-2025-014 · Documento 2 de 3». También se usa para nombrar las descargas. Si lo dejás vacío y el nombre del archivo parece llevar la carátula o el número de expediente, la herramienta lo avisa al seudonimizar: completalo o cambiale el nombre al PDF antes de descargar.

**Datos con formato fijo.** Tildá los que quieras reemplazar: DNI, CUIT/CUIL, CBU, correos (incluso si el OCR leyó la arroba como «Q»), teléfonos, domicilios, calles con número y números de expediente. Estos últimos vienen activados y se reconocen también sin la palabra «Expediente» delante (por ejemplo, `CNT 12345/2020/CA1`).

**Nombres a reemplazar**
1. Cargá las **partes de la causa** (recomendado): en «Actora / actores», «Demandada / demandados», «Terceros» y «Testigos», al menos un nombre o apellido de cada uno, uno por línea, escritos como quieras. Los testigos quedan como [TESTIGO_1], [TESTIGO_2], etc. En **«Otros intervinientes»** va cualquier otra persona o entidad de la causa, de cualquier fuero; si le agregás «= ROL», el código lleva ese rol: `García, Ana = CURADORA` queda como [CURADORA_1] y `Seguros del Sur S.A. = ASEGURADORA` como [ASEGURADORA_1]. El botón **Sugerir partes desde el texto** las completa a partir de frases como «X promueve demanda contra A, B y C», de la carátula y de menciones como «el testigo Hernán Gutiérrez»; revisá siempre la sugerencia. Cada parte se reemplaza por [ACTOR_1], [DEMANDADO_1], etc., con todas las formas en que aparezca (si cargás «Carrizo», también se reemplaza «OSVALDO CLAUDIO CARRIZO»; si cargás «Viajes del Sur SA», también «Viajes del Sur»).
   - **El orden de los nombres no importa.** «Rojas, Juan Martín», «Juan Martín Rojas» y «ROJAS JUAN MARTIN» son la misma persona. Con coma, lo que va antes es el apellido. Sin coma, la herramienta distingue el apellido porque el resto son nombres de pila frecuentes. En nombres extranjeros, donde no hay manera de saber el orden, prueba con las palabras de los extremos. Igual conviene revisar la tabla.
   - **Desde capturas de pantalla.** En el sistema de expedientes, abrí la pestaña «Intervinientes», sacá una captura (en Windows, tecla Windows + Shift + S) y pegala en la herramienta con Ctrl + V. También podés arrastrar las imágenes o elegirlas con un clic. Si las partes ocupan varias pantallas, pegá una captura por vez. La herramienta las lee con OCR dentro del navegador y carga cada interviniente en su recuadro, sin repetir los que ya estén: los terceros y citados en garantía van a «Terceros», y los tutores y curadores, a «Otros intervinientes». Al terminar informa cuántos nombres leyó, cuántos cargó y cuántos ya estaban. No carga letrados, peritos ni fiscales. Los nombres se cargan tal como figuran en la pantalla, sin importar el orden; revisá los recuadros, sobre todo con nombres extranjeros. Las imágenes no se guardan.
2. Tocá **Buscar posibles nombres en el texto**. La herramienta propone candidatos:
   - **Parientes con el mismo apellido** (por ejemplo, la actora y su padre fallecido): cargá a la parte con nombre completo y al pariente en «Otros nombres», con su propia etiqueta (`Quiroga, Claudio = CAUSANTE`). El apellido suelto, que podría ser de cualquiera de los dos, queda como `[APELLIDO_1]`.
   - Si cargaste las partes, la lista se divide en dos: **Partes de la causa**, tildadas, y **Otros nombres**, destildados, que se toman como posibles antecedentes, testigos o citas. Tildá los que también quieras reemplazar, por ejemplo un testigo.
   - Si no cargaste partes, vienen **tildados** los que aparecen en la carátula o después de «Sr.», «actora», «testigo», etc.
   - Y vienen **destildados** los letrados y profesionales, porque su nombre suele conservarse.
   - Las formas cortas se agrupan con la completa («también como: Micaela Pereyra, Pereyra»).
   - Los cargos sueltos («Gerente Comercial», «Perito Contador») ya no se proponen como si fueran nombres.
   - El número de «veces» cuenta las apariciones reales en el texto, sumando todas las formas del nombre.
   - El cuadrito **Seleccionar todos** marca o desmarca la lista entera.
3. Tocá **Agregar a la lista** y revisá la lista. Si cargaste partes, ellas no se copian acá: se reemplazan solas desde sus recuadros, incluso cuando aparecen enumeradas («A, B y C») o con otras formas del nombre. La lista queda para los otros nombres que tildes. Formato:
   - Uno por línea, escritos como quieras (`Apellido, Nombres` ayuda a identificar el apellido, pero no es obligatorio).
   - Para elegir el código: `Pérez, Juan Carlos = ACTOR`.
   - La misma persona escrita de formas distintas, en una línea separadas por `|`: `Pérez, Tomás Daniel | Tomi Pérez = ACTOR`.
   - Si dos líneas tienen las mismas palabras en otro orden, se unen solas. Lo que va entre paréntesis se ignora.
4. Opciones:
   - **Reconocer el primer nombre con el apellido** («Tomás Pérez» por «Tomás Daniel Pérez»). Destildala si hay parientes con el mismo nombre.
   - **Reemplazar el apellido solo**, únicamente cuando aparece con mayúscula, para no tocar palabras comunes («la paz social» no se toca aunque haya un «Paz» en la lista). No reemplaza un apellido que aparece pegado a otras dos palabras con mayúscula ajenas a la parte («JUAN CARLOS CERUTTI» no es el testigo «Juan»).
5. Tocá **Seudonimizar**.

**Resultado**
- El texto seudonimizado, para copiar o descargar.
- **Lo que se quitó** (encabezados), para controlar.
- La **tabla de equivalencias**: cada código, el dato original y cuántas veces apareció. Marca en rojo los nombres de la lista que no aparecen en el texto, que suele indicar un error de tipeo. Si detecta nombres probables que no están en la lista, avisa.
- **Descargar tabla (.csv)**: guardala solo en tu equipo. Se descarga con «NO-COMPARTIR» en el nombre.

### Paso 4. Restaurar los nombres

Cuando el modelo te devuelva un análisis con códigos:
1. Abrí **Restaurar los nombres en una respuesta**.
2. Pegá la respuesta. Se usa la tabla de la sesión, o una .csv guardada antes (**Cargar tabla .csv**).
3. Tocá **Restaurar**.

Reconoce los códigos aunque el modelo cambie mayúsculas o corchetes (`[Persona 1]`, `[persona-1]`) y avisa si quedó alguno sin reconocer. En la tabla, la columna **Al restaurar, mostrar como** permite elegir la forma («Juan Carlos Pérez» o solo «Pérez»).

Para que el modelo respete los códigos, agregá a tu consulta: *«Mantené los códigos entre corchetes, como [PERSONA_1], exactamente como están.»*

---

## Qué pasa con tus datos

| Etapa | Dónde ocurre | Sale algo de tu computadora |
|---|---|---|
| Abrir el PDF | En la memoria del navegador | No |
| Pasar a texto | En el navegador, con PDF.js y sus decodificadores de imágenes | No |
| OCR | En el navegador, con Tesseract.js | No |
| Recorte y seudonimización | En el navegador, con reglas de búsqueda y reemplazo | No |
| Tabla de equivalencias | En la memoria de la página; solo se guarda si la descargás | No |
| Botón **Borrar todo** o cerrar la pestaña | Se borra todo de la página | — |
| Archivos que descargaste (texto, tabla CSV) | Quedan en tu carpeta de descargas | Solo si esa carpeta se sincroniza con la nube |

**No hay ninguna conexión.** Los programas (PDF.js 6.4.299, de Mozilla, con sus decodificadores de imágenes escaneadas, y Tesseract.js 5.1.1) y el diccionario de castellano para el OCR están dentro del archivo, y la página le indica al navegador que bloquee cualquier conexión hacia afuera. Aunque hubiera un error en el código, el navegador no dejaría salir nada. La herramienta no tiene servidor propio: no hay nadie del otro lado que pueda recibir un documento.

**Seguridad del lector de PDF.** Se usa una versión de PDF.js sin fallas conocidas, posterior a la corrección de CVE-2024-4367 (una falla que permitía ejecutar código con un PDF armado a propósito).

**Por qué no usar sitios en línea para cortar o convertir PDF.** Esos servicios procesan el archivo en sus servidores, así que el documento pasa por la computadora de un tercero. Esta herramienta hace ese trabajo en tu navegador.

---

## Cómo comprobar la privacidad vos mismo

No hace falta creer en lo que dice este manual. Estas pruebas no requieren conocimientos técnicos.

### Prueba 1. Sin internet

1. Abrí la página (o el archivo descargado).
2. Desconectá el wifi (o el cable).
3. Convertí un PDF, incluso uno escaneado que necesite OCR, y seudonimizalo.

Funciona igual, porque el documento nunca necesitó la red. Un servicio en línea, sin conexión, no puede hacer nada.

### Prueba 2. Mirar el tráfico de red

1. Abrí la página y apretá **F12** (se abren las herramientas del navegador).
2. Elegí la pestaña **Red** (o **Network**).
3. Convertí y seudonimizá un documento.

No vas a ver ninguna conexión a internet mientras trabajás. Si abriste la versión en línea, solo aparece la carga inicial de la página.

### Prueba 3. Revisar el código

El código completo está en este repositorio. La primera línea relevante es la política de seguridad (`Content-Security-Policy`, al principio del archivo): `default-src 'none'` y `connect-src blob: data:` significan que el navegador no permite ninguna conexión hacia afuera. La única dirección de internet que el código intenta usar a propósito es `prueba-de-aislamiento.invalid`, un dominio que no existe: la herramienta la usa para comprobar al arrancar que el bloqueo funciona.

---

## Recomendaciones de uso seguro

La herramienta no envía nada, pero algunas funciones del navegador pueden hacerlo en cualquier página:

- **Corrector ortográfico mejorado.** El modo «mejorado» de Chrome y el corrector de Microsoft en Edge revisan en la nube lo que escribís. La herramienta desactiva el corrector en todos sus campos, así que no se aplica. Para el resto de tu navegación, en Chrome: *Configuración → Idiomas → Revisión ortográfica → Básica*.
- **Asistentes de IA del navegador** (Gemini en Chrome, Copilot en Edge). Actúan cuando los abrís y les pedís algo sobre la página. No los uses con la herramienta abierta.
- **Extensiones.** Algunas pueden leer el contenido de las páginas. Quitá las que no reconozcas (*Menú → Extensiones → Administrar extensiones*).
- **Tabla de equivalencias.** Es la llave para volver a identificar a las personas. Nunca la envíes junto con el texto seudonimizado, y guardala aparte. Si la tabla viaja, la seudonimización no sirve.
- **Carpeta de descargas sincronizada.** Si tu carpeta de Descargas o Documentos se sincroniza con OneDrive, iCloud o Google Drive, lo que descargues (texto y tabla) se sube a esa nube. Guardá esos archivos en una carpeta que no se sincronice.
- **Nombre del archivo.** El PDF original suele llevar la carátula o el número de expediente en el nombre. Cambiáselo antes de convertir, o completá «Número de causa propio».
- **Al terminar, tocá «Borrar todo».** Vacía todos los campos de la página. Cerrar la pestaña también borra todo.
- **Firma digital.** Cualquier herramienta que recorte un PDF genera un archivo nuevo sin la firma digital válida. Para verificar firmas, usá siempre el PDF original.

---

## Criterio oficial de anonimización

La herramienta reemplaza a las partes en todos los casos. Los criterios oficiales suelen ser más acotados. Como referencia, el Anexo I de la [Resolución TSJ CABA n.º 82/2016](https://tsjbaires.gov.ar/repositorio/decisiones/2016/RES_2016_082.pdf) protege la identidad de:

- niñas, niños y adolescentes, y los nombres de sus padres o representantes legales;
- mayores de edad con algún padecimiento mental;
- personas comprendidas en la ley 23.798 (VIH);
- portadores de otras enfermedades infecciosas;
- mujeres que dieron a luz a niños con una patología grave involucrada en el proceso;
- personas con adicciones;
- quienes litigan en cuestiones de familia (reconocimiento de hijos, divorcio, tenencia, adopción, cuotas alimentarias);
- quienes litigan en cuestiones de naturaleza racial, étnica, religiosa o sexual;
- víctimas de violencia de género o doméstica;
- personas que deban protegerse por razones de decoro;
- personas cuya intimidad resulte afectada.

En esos casos el control no termina en el nombre: alcanza a padres, representantes y familiares, a domicilios o lugares específicos, a los datos de la carátula y a toda circunstancia que permita reconstruir la identidad. **La herramienta no detecta estos supuestos por sí sola.** Si el caso toca alguno, cargá a mano los nombres de familiares y representantes en «Otros nombres a reemplazar» y revisá el texto. En principio no hay deber de anonimizar por la sola materia del expediente (cuestiones tributarias, ejecuciones fiscales, contrataciones públicas, diferencias salariales de empleo público y similares).

---

## Cómo comprobar que funciona

Pegá este texto ficticio en el paso 2 y seguí el paso 3 con las opciones por defecto, tocando **Buscar posibles nombres** y **Agregar a la lista** antes de **Seudonimizar**:

```
INTERPONE RECURSO DE QUEJA Excmo. Tribunal: Juan Martín Ríos, letrado apoderado de la demandada, constituyendo domicilio en Corrientes 1234 piso 5 CABA, respetuosamente digo: 1. Que vengo a recurrir la sentencia dictada en los autos caratulados GÓMEZ, LAURA BEATRIZ c/ LA ESTRELLA S.A. s/ DESPIDO. La actora Laura Gómez, DNI 30.123.456, CUIL 27-30123456-4, tel. 11 5555-1234, correo lgomez@correo.com, reclamó. El testigo Pablo Díaz declaró. La Sra. Gómez cobraba por CBU 0170099220000067797370. Se plantea la inconstitucionalidad del art. 7 de la ley 27.802.

RIOS JUAN MARTIN - CUIL 20-25111222-3

FIRMADO ELECTRONICAMENTE 28/05/2025 15:46:21
```

Resultado esperado:
- El encabezado hasta «digo:» desaparece y queda «INTERPONE RECURSO DE QUEJA».
- Gómez aparece como el mismo código en sus tres formas (carátula, «Laura Gómez», «Sra. Gómez»). La empresa queda como `[EMPRESA_1]` y el testigo con otro código.
- DNI, CUIL, teléfono, correo y CBU quedan reemplazados.
- En la firma queda «RIOS JUAN MARTIN» y la fecha, sin el CUIL.
- Ríos, el letrado, figura entre los candidatos pero destildado.
- La mención a la ley 27.802 y a la inconstitucionalidad queda intacta.

Después, pegá en **Restaurar** una frase como *«[Persona 1] reclamó a [empresa_1]»* y comprobá que vuelven los nombres reales.

---

## Otros usos

Aunque las reglas están afinadas para escritos judiciales, la conversión, la selección de páginas, el OCR y la seudonimización sirven para cualquier documento con datos personales: expedientes administrativos, sumarios, legajos, contratos o historias clínicas.

Dos aclaraciones para esos casos:
- **Algunas funciones son propias del ámbito judicial.** El recorte del encabezado busca «digo:» y el buscador de nombres reconoce la carátula o palabras como «actora» y «testigo». En otros documentos esas funciones no actúan, y los nombres hay que cargarlos en la lista.
- **Hay identificadores propios de cada ámbito que todavía no se detectan solos.** En una historia clínica, por ejemplo, el número de historia, el de afiliado a una obra social o la matrícula de un profesional. Se pueden agregar a la lista de nombres para que se reemplacen. Los datos de salud son datos sensibles según la ley 25.326, así que la revisión humana es todavía más importante.

---

## Por qué cada PDF se comporta distinto

No hay un formato uniforme para los escritos que los profesionales suben al sistema. Cada uno los genera a su manera, y eso cambia mucho lo que la herramienta puede leer:

- **PDF con texto**, generados desde un procesador de textos: se leen directo, sin OCR, y es el caso más confiable.
- **Escaneos con reconocimiento de caracteres ya aplicado**: traen una capa de texto hecha por otro programa, que a veces incluye errores, como letras de otro alfabeto que se ven iguales a las nuestras.
- **Fotos o escaneos sin texto**: cada hoja es una imagen y se leen con el OCR de la herramienta.
- **Escaneos en blanco y negro de 1 bit** (compresión CCITT o JBIG2, como los que genera el PJN) y **escaneos en JPEG 2000**: necesitan decodificadores propios, que también vienen dentro del archivo. Si alguna imagen igual no se puede leer, la página se ve en blanco y la herramienta lo avisa («páginas con una imagen que no se pudo leer»), en lugar de darla por leída con OCR. En ese caso, guardá esas páginas como imagen (JPG) y convertilas de nuevo.
- **PDF con texto ilegible**: algunos programas (por ejemplo, PDFCreator) guardan las letras con fuentes de codificación propia; en pantalla se leen bien, pero al extraer el texto salen símbolos («!"#$%&…»). La herramienta lo detecta y lee esas páginas con OCR, avisando cuáles fueron.
- **Documentos "impresos" a PDF** (por ejemplo, con "Microsoft Print to PDF"): también quedan como imágenes, incluida la firma digital, que pasa a ser parte del dibujo de la página.
- **PDF que guardan las palabras de un renglón en desorden** (por ejemplo, una palabra en negrita después del resto): la herramienta las reordena según su posición en la hoja.

Además, algunos traen numeración de renglones en el margen y otros firmas digitales en recuadros aparte o como texto de la página. La herramienta está preparada para todas estas variantes y avisa qué hizo en cada caso. Aun así, como cada profesional arma sus escritos de una forma distinta, puede aparecer un formato que no esté contemplado. Por eso conviene revisar siempre los avisos y comparar con el original las páginas marcadas.

## Limitaciones

- **Datos indirectos**: empleador, cargo, barrio, fechas o montos no se reemplazan. La revisión humana es obligatoria.
- **Categorías protegidas**: la herramienta no detecta si el caso involucra menores, salud, violencia de género u otro supuesto del criterio oficial. Lo decide y lo controla el operador.
- **Nombres fuera de la lista**: la herramienta propone candidatos y avisa si detecta nombres probables sin incluir, pero puede pasar alguno por alto.
- **Nombres extranjeros**: si ninguna palabra es un nombre de pila conocido, no se sabe cuál es el apellido; puede quedar alguna palabra suelta. Revisá la tabla.
- **Parientes con el mismo apellido**: con «apellido solo» activado, comparten código. En esos casos conviene desactivar esa opción y cargar a cada uno con su nombre completo.
- **Encabezados sin «digo:» en la primera página**: no se recortan, y la herramienta avisa.
- **La carátula en el cuerpo del escrito**: si se repite después de «digo:», no se borra; se seudonimiza como el resto del texto.
- **Nombre del archivo**: la herramienta avisa si parece llevar la carátula, pero no puede cambiarlo sola.
- **Estudios médicos de causas ART**: no hay detección automática. Se dejan afuera eligiendo las páginas que se convierten.
- **No genera un PDF nuevo**: selecciona páginas para pasarlas a texto. Para obtener un PDF recortado, en el navegador: Ctrl + P, «Guardar como PDF», «Páginas: Personalizado».
- **OCR**: depende de la calidad del escaneo. Revisá siempre las páginas marcadas.
- **Roles de otros fueros**: el buscador automático reconoce nombres después de palabras como «actora», «demandado», «testigo», «imputado», «denunciante», «damnificado» o «causante». Todavía no usa como pista otros roles (querellante, víctima, progenitor, cónyuge, heredero, acreedor, fallido…): esos nombres hay que cargarlos en los recuadros de partes o en «Otros intervinientes».
- **Archivo descargado**: no se actualiza solo; hay que bajar cada versión nueva. El OCR requiere un navegador de 2021 en adelante.
- **No reconoce identificadores clínicos** (número de historia clínica, afiliado, matrícula): hay que cargarlos en la lista.

---

## Créditos y licencia

- Lectura de PDF: [PDF.js](https://mozilla.github.io/pdf.js/), de Mozilla (licencia Apache 2.0), con sus decodificadores de escaneos CCITT y JBIG2 (basado en [PDFium](https://pdfium.googlesource.com/pdfium/), BSD de 3 cláusulas) y JPEG 2000 (basado en [OpenJPEG](https://github.com/uclouvain/openjpeg), BSD de 2 cláusulas).
- OCR: [Tesseract.js](https://github.com/naptha/tesseract.js) y el motor Tesseract OCR (licencia Apache 2.0), con las librerías de imágenes que incorporan (Leptonica, libjpeg, libpng, libtiff, libwebp, giflib, zlib y OpenLibm). Este software se basa en parte en el trabajo del Independent JPEG Group.
- El detalle de cada componente y sus licencias completas están en [LICENCIAS-DE-TERCEROS.md](LICENCIAS-DE-TERCEROS.md).
- El código propio de esta herramienta se distribuye con **licencia MIT** (ver [LICENSE](LICENSE)): se puede usar, copiar y modificar libremente, sin garantía de ningún tipo.

## Versión publicada

| Archivo | Fecha | Huella SHA-256 |
|---|---|---|
| `optimizador-juridico-privacidad.html` | 02/12/2026 | `4ecb6f9d17360cb8ac592699ca722c5f90b2a91594d9f31c1efac1082e82fa72` |

Desarrollada por **@derechoconia** (Instagram, X, TikTok) · [derechoconia.ar](https://derechoconia.ar), con la asistencia de **Claude Opus 5.5** ([Anthropic](https://www.anthropic.com)) en el código y la documentación.
