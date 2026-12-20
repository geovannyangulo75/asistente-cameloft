# Asistente de Cameloft Analytics SAS con documentos, base vectorial y RAG en Telegram

Cameloft Analytics SAS atiende a sus clientes con información que vive en
documentos sobre sus servicios, precios de referencia, soluciones por sector
y metodología de trabajo. Son archivos Word y PDF que combinan texto y tablas.
El proyecto adapta el [asistente de SuperFresco trabajado en clase](https://github.com/leoe21/asistente-superfresco).

Este repositorio convierte esos documentos en una base de datos vectorial y la
pone a responder preguntas de clientes por Telegram. El asistente se llama
Cami. La consulta documental se procesa en su computador y los mensajes pasan por Telegram. El modelo de lenguaje lo ejecuta Ollama y la
base vectorial es ChromaDB, sin servicios pagos ni llaves de nube.

La técnica se llama RAG (Retrieval-Augmented Generation, generación aumentada
por recuperación). El modelo de lenguaje no responde de memoria: primero se
buscan en la base vectorial los fragmentos de documento que se parecen a la
pregunta, y el modelo redacta la respuesta leyendo solo esos fragmentos.

## El recorrido completo

```mermaid
flowchart TD
    A[0. Google Drive] --> B[Word y PDF locales]
    B --> C[1. Extraer texto]
    C -->|Texto disponible| D[2. Fragmentar]
    C -->|Página PDF sin texto| E[OCR con gemma3:4b]
    E --> D
    D --> F[3. Vectorizar con embeddinggemma]
    F --> G[4. Guardar en ChromaDB]
    G --> H[Buscar los cuatro fragmentos más cercanos]
    I[Pregunta por consola o Telegram] --> H
    H --> J{¿Hay evidencia dentro del límite?}
    J -->|Sí| K[5. Redactar con fuentes o rechazar]
    J -->|No| L[Informar que falta información]
    K --> M[Responder al cliente]
    L --> M
    M -->|Telegram con registro y consentimiento| N[PostgreSQL]
```

Cada número corresponde a un archivo de la carpeta `rag/`. Ejecute `indexar.py`
una vez y cada vez que cambien los documentos. La búsqueda se repite en cada pregunta.

## Documentos y fuentes

Los siete archivos proceden del material de Cameloft Analytics SAS suministrado para el proyecto.
La [carpeta de Drive configurada](https://drive.google.com/drive/folders/1VRNhBoou34hD2Om8BIi9B04CKr95-sFM?usp=sharing)
es la del proyecto original. Antes de sincronizar, compruebe que contiene estas
versiones autorizadas y que se puede abrir con el enlace.

| Archivo | Fuente y contenido |
|---|---|
| `01_Presentacion_Corporativa_Cameloft_Analytics.pdf` | Cameloft Analytics SAS, presentación de la empresa y el equipo |
| `02_Portafolio_de_Servicios_Cameloft_Analytics.docx` | Cameloft Analytics SAS, alcance y duración de los servicios |
| `03_Precios_de_Referencia_y_Condiciones_Comerciales.pdf` | Cameloft Analytics SAS, tarifas de referencia 2026–2027 |
| `04_Soluciones_por_Sector_Cameloft_Analytics.docx` | Cameloft Analytics SAS, problemas y soluciones por sector |
| `05_Preguntas_Frecuentes_Clientes_Cameloft.pdf` | Cameloft Analytics SAS, preguntas frecuentes de clientes |
| `06_Metodologia_y_Proceso_de_Trabajo_Cameloft.docx` | Cameloft Analytics SAS, etapas del proyecto y soporte |
| `07_Guia_de_Atencion_al_Cliente_Potencial.docx` | Cameloft Analytics SAS, pautas de atención y orientación al cliente |

Los tres PDF suman 15 páginas con texto seleccionable. Confirme que los cuatro
Word suman al menos cinco páginas para alcanzar las 20 que pide el trabajo.

## Estructura del repositorio

```
cameloft/
├── documentos/            copia de los Word y PDF que están en Drive
├── rag/
│   ├── drive.py           paso 0: conectarse a Google Drive
│   ├── extraer.py         paso 1: Word y PDF a texto
│   ├── fragmentar.py      paso 2: texto a fragmentos
│   ├── vectorizar.py      paso 3: fragmentos a vectores (embeddings)
│   ├── base_vectorial.py  paso 4: guardar y buscar en ChromaDB
│   └── responder.py       paso 5: RAG = buscar + redactar con el modelo
├── config.py              enlace de Drive, modelos y parámetros
├── indexar.py             corre los pasos 0 a 4 de una vez
├── preguntar.py           conversación con Cami en la consola
├── ver_vector.py          ver una palabra o una frase convertida en vector
├── ver_base.py            ver las filas guardadas en la base vectorial
├── comparar_modelos.py    ejemplo del curso para la interfaz original de responder.py
├── comparar_busquedas.py  búsqueda por palabra contra búsqueda por significado
├── bot_telegram.py        Cami en Telegram
├── registro.py            guarda las conversaciones de Telegram con consentimiento
├── evaluacion/
│   ├── preguntas_prueba.csv  preguntas, respuestas y documentos esperados
│   └── resultados.md      comparación de las dos pruebas
├── sql/
│   ├── 01_tabla_conversaciones.sql
│   └── 02_consultas.sql
├── requirements.txt       librerías de Python
└── .env.example           plantilla para Telegram y PostgreSQL
```

Los auxiliares `ver_vector.py`, `ver_base.py`, `comparar_modelos.py` y
`comparar_busquedas.py` pertenecen al proyecto original. Si su copia no los
incluye, omita las pruebas que los utilizan.

## Requisitos

1. [Git](https://git-scm.com/downloads/win), que en Windows trae la terminal Git Bash.
2. [Visual Studio Code](https://code.visualstudio.com/download), para ver y editar los archivos.
3. [Python 3.12](https://www.python.org/downloads/release/python-31210/). En el
   instalador, marque la casilla "Add python.exe to PATH".
4. [Ollama](https://ollama.com/download). Después de instalarlo, descargue los
   dos modelos (unos 4 GB en total, una sola vez):

   ```
   ollama pull embeddinggemma
   ollama pull gemma3:4b
   ```

   `embeddinggemma` convierte texto en vectores y `gemma3:4b` es el modelo de
   lenguaje que redacta las respuestas. Según la memoria RAM de su computador
   puede usar otro (ver "Elegir el modelo según la memoria").

5. Una cuenta de GitHub y una de Telegram.

6. PostgreSQL para registrar las conversaciones del trabajo final. Puede probar
   el asistente sin configurar la base de datos.

## Obtener su copia del proyecto

Si ya tiene la carpeta del proyecto, pase a la instalación. Para clonar el repositorio
del grupo, abra Git Bash y sustituya `SU-USUARIO` y `SU-REPOSITORIO` por los datos de GitHub.

```bash
mkdir -p /c/curso
cd /c/curso
git clone https://github.com/SU-USUARIO/SU-REPOSITORIO.git cameloft
cd cameloft
code .
```

## Instalación

Todos los comandos se escriben en Git Bash, dentro de la carpeta del proyecto.
Se trabaja en un entorno virtual, igual que en el proyecto ETL del Módulo 3:

```
python -m venv .venv             # 1. crear el entorno (carpeta .venv)
source .venv/Scripts/activate    # 2. activarlo (aparece (.venv) en la terminal)
pip install -r requirements.txt  # 3. instalar las librerías
cp -n .env.example .env          # 4. crear .env solo si aún no existe
```

En Mac o Linux el paso 2 es `source .venv/bin/activate`.

Los documentos no vienen en el repositorio: el proyecto se conecta a una carpeta
de Google Drive y los trae (paso 0). Si recibió el proyecto con la carpeta
`documentos/` incluida, también puede trabajar con la copia local.

## Paso a paso

Todos los comandos se corren desde la carpeta `cameloft`, con el
entorno virtual activo.

### Paso 0. Conectar con Google Drive

Si la carpeta de Drive es otra, actualice `CARPETA_DRIVE` en `config.py` y el enlace
de este README. La variable del mismo nombre en `.env` tiene prioridad.
Para usar el enlace de `config.py`, quite la línea `CARPETA_DRIVE=` de `.env`.
Déjela vacía solo para trabajar con los archivos locales. La sincronización
mueve a `documentos_anteriores/` los archivos locales que no estén en Drive.

Ejemplo de sincronización con los siete archivos

```
python -m rag.drive
```

```
0. Drive:      conectando... (puede tardar medio minuto)
0. Drive:      7 documentos copiados en documentos/
```

`drive.py` entra a la carpeta de Drive indicada en `config.py` (`CARPETA_DRIVE`)
y deja una copia de sus Word y PDF en `documentos/`. No pide usuario ni
contraseña si la carpeta está compartida como "Cualquier persona con el
enlace". Si no hay conexión, usa los archivos que ya estén en `documentos/`.

### Paso 1. Extraer el texto

```
python -m rag.extraer
```

Lee cada documento de `documentos/` y lo convierte en bloques de texto con su
procedencia. Un PDF entrega un bloque por página con texto legible. Un Word entrega un bloque por
sección, porque sus títulos tienen estilo (Título 1, Título 2) y el programa
los reconoce. Las tablas de Word se convierten en líneas del tipo
`Línea: 1. Análisis de datos y BI | Producto de entrada: Diagnóstico Datos 360 (gratis para pymes)`.

En la prueba local con los siete documentos se extrajeron **108 bloques**.

#### OCR de un documento escaneado

Si una página PDF no contiene texto extraíble, `rag/extraer.py` la convierte en
una imagen con PDFium y Pillow. Ollama usa `gemma3:4b` para transcribirla. El
fragmento conserva el archivo y la página con la marca `(OCR)`. Este paso
requiere tener descargado `gemma3:4b` aunque use otro modelo para redactar.

Para demostrar el bono, agregue un PDF escaneado autorizado con un dato que
solo figure allí. Vuelva a ejecutar `python indexar.py`, coteje la transcripción
con el original y muestre en Telegram una pregunta sobre ese dato con su fuente.
El escaneo adicional y su prueba están pendientes.

### Paso 2. Fragmentar

```
python -c "from rag.fragmentar import fragmentar, extraer_documentos; print(len(fragmentar(extraer_documentos())))"
```

Un bloque puede ser largo y hablar de varias cosas. Se parte en fragmentos de
unos 600 caracteres, sin cortar líneas a la mitad. Cada fragmento repite la
última línea del anterior (solapamiento), para que una idea partida en dos no
se pierda, y lleva un encabezado con su origen, por ejemplo
`[01 Presentacion Corporativa Cameloft Analytics - página 1]`.

```
191
```

Los 191 fragmentos obtenidos con los siete documentos tienen entre 136 y 757
caracteres, incluidos el encabezado y el solapamiento.

### Paso 3. Vectorizar

Un embedding es una lista de números que representa el significado de un
texto. Frases que dicen lo mismo con otras palabras quedan con vectores
parecidos. Puede comprobar la dimensión de un vector con Ollama activo.

```bash
python -c "from rag.vectorizar import vectorizar; print(len(vectorizar(['Tablero Express'])[0]))"
```

Si conserva el auxiliar original `ver_vector.py` y la función `similitud` en
`rag/vectorizar.py`, también puede probar con sus propias palabras.

```
python ver_vector.py
```

```
Texto: casa
  Tokens:      3  (pedazos del texto, más una marca de inicio y otra de fin)
  Dimensiones: 768
  Vector:      [-0.219, -0.009, -0.011, 0.011, -0.004, 0.032, ... ]

Texto: hogar
  ...
  Parecido con "casa": 0.91

Texto: caza
  ...
  Parecido con "casa": 0.68
```

El modelo no convierte letras en números. Primero parte el texto en tokens
(pedazos de palabra) y con todos ellos calcula un solo vector de 768
dimensiones que representa el significado. Por eso "casa" se parece más a
"hogar", que no comparte casi letras, que a "caza". Un texto largo o uno de una
sola palabra producen un vector del mismo tamaño.

### Paso 4. Indexar y buscar

```
python indexar.py
```

Trae los documentos de Drive, corre los pasos 1 a 3 sobre todos y guarda
fragmentos y vectores en ChromaDB, en la carpeta `base_vectorial/`. Se vuelve a
correr cada vez que cambian los documentos: borra la colección y la crea de
nuevo. La colección se llama `cameloft_analytics`. Con los siete archivos de
referencia, compruebe que la extracción indique 108 bloques y la fragmentación
191 fragmentos. Al añadir el escaneo, las cantidades pueden cambiar.

Para ver lo que quedó guardado, todas las filas con el comienzo de su texto y de
su vector:

```
python ver_base.py
```

Y una fila completa, con su id, texto, metadatos y vector:

```
python ver_base.py frag-0016
```

Con la base creada, se puede buscar sin modelo de lenguaje:

```
python -m rag.base_vectorial "¿Qué incluye Tablero Express?"
```

La distancia es 1 menos la similitud del coseno. Cuanto menor es, más se parece
el fragmento a la pregunta. Revise el archivo y la sección de cada coincidencia.

La diferencia con una búsqueda por palabras se ve mejor así:

```bash
python comparar_busquedas.py "¿Cuánto demora la entrega de un tablero?" demora
```

### Paso 5. Responder con RAG

```bash
python -c "from rag.responder import responder; print(responder('¿Cuántas fuentes de datos incluye Tablero Express?')[0])"
```

`responder.py` busca los cuatro fragmentos más cercanos y toma como contexto
los que cumplen `DISTANCIA_MAXIMA`. Si ninguno cumple el límite, Cami rechaza
la pregunta sin consultar al modelo. Si el contexto resulta insuficiente,
el modelo también debe rechazarla.

Para verificar la respuesta, consulte el apartado de Tablero Express en
`02_Portafolio_de_Servicios_Cameloft_Analytics.docx`. El servicio incluye
conexión a una o dos fuentes de datos. Pruebe también «¿Cuál es la capital
de Canadá?». Cami debería indicar que esa información no está en los documentos.

### Paso 6. Conversar en la consola

```
python preguntar.py
```

Un ciclo de preguntas y respuestas. Se escribe `salir` para terminar. Sirve para
probar el asistente antes de conectarlo a Telegram. La consola muestra las
fuentes citadas y el tiempo en segundos. Con el módulo de Cameloft, también
muestra los fragmentos recuperados y sus distancias para la evaluación.

### Paso 7. Cami en Telegram

1. En Telegram, busque `@BotFather` (tiene la marca de verificación azul).
2. Envíele `/newbot`. Le pedirá un nombre visible (por ejemplo, `Cami
   Cameloft Analytics`) y un nombre de usuario que termine en `bot` (por ejemplo,
   `cami_cameloft_ana_bot`).
3. BotFather responde con un token, una cadena del tipo `123456789:AAF...`.
4. Abra el archivo `.env` y pegue el token en la línea `TELEGRAM_TOKEN=`.
   Guarde el archivo.
5. Corra el bot:

   ```
   python bot_telegram.py
   ```

6. Abra en un chat privado el enlace que le dio BotFather (`t.me/su_bot`) y envíe `/start`.

El bot muestra botones con preguntas de ejemplo, indica "escribiendo..."
mientras el modelo redacta y cita el documento de donde salió la respuesta.
Funciona por sondeo (polling): el programa le pregunta a Telegram cada pocos
segundos si hay mensajes nuevos. Por eso no se necesita un servidor público,
pero el bot solo responde mientras `bot_telegram.py` esté corriendo en su
equipo.

## Parámetros para experimentar

Todos están en `config.py`:

| Parámetro | Valor | Qué cambia |
|---|---|---|
| `CARPETA_DRIVE` | enlace de Drive en config.py | La carpeta de Google Drive de donde salen los documentos. |
| `TAMANO_FRAGMENTO` | 600 | Fragmentos más grandes dan más contexto, pero mezclan temas. Después de cambiarlo, corra de nuevo `indexar.py`. |
| `FRAGMENTOS_A_RECUPERAR` | 4 | Cuántos fragmentos lee el modelo antes de responder. |
| `DISTANCIA_MAXIMA` | 0.62 | Valor inicial del curso. Compare las dos rondas antes de fijar el límite definitivo. |
| `MODELO_LLM` | gemma3:4b | El modelo que redacta. Ver la sección siguiente. |

## Elegir el modelo según la memoria

| Memoria RAM del equipo | Modelo | Descarga |
|---|---|---|
| 8 GB o menos | `llama3.2:3b` | 2 GB |
| De 9 a 15 GB | `gemma3:4b` (el de la clase) | 3,4 GB |
| 16 o 24 GB | `gemma4:12b` | 8 GB |
| 32 GB o más | `gemma4:26b` | 18 GB |

Se descarga con `ollama pull` y se activa con una línea en el archivo `.env`:

```
ollama pull gemma4:12b
```

```
MODELO_LLM=gemma4:12b
```

Un modelo más grande ocupa más memoria y puede tardar más, sobre todo en un
equipo sin tarjeta gráfica. Mantenga el mismo modelo durante las dos rondas
para medir únicamente el efecto de cambiar la distancia.

## Evaluación de las respuestas

Ejecute `python preguntar.py` con las [15 preguntas de prueba](evaluacion/preguntas_prueba.csv).
Hay 12 preguntas sobre los documentos y tres de otros temas. Mantenga el orden,
los documentos, el equipo, el modelo, el tamaño de fragmento y los cuatro candidatos.
Haga una pregunta de calentamiento antes de cada ronda y exclúyala del cálculo.

1. Pruebe con `DISTANCIA_MAXIMA = 0.62`, el valor de partida del curso.
2. Cambie solo ese valor a `0.55` en `config.py`. Reinicie la consola y repita las
   15 preguntas. No necesita volver a indexar para cambiar la distancia.
3. Compare los documentos recuperados dentro del límite con el archivo esperado.
   Verifique por separado si la fuente citada respalda la respuesta. Clasifique
   cada respuesta interna como correcta, parcial o incorrecta. Cuente los rechazos
   externos y divida la suma de los 15 tiempos por 15.

| Ronda | Distancia máxima | Documento correcto /12 | Correctas /12 | Parciales /12 | Incorrectas /12 | Rechazos externos /3 | Tiempo medio (s) |
|---|---|---|---|---|---|---|---|
| A | 0,62 | — | — | — | — | — | — |
| B | 0,55 | — | — | — | — | — | — |

**Resultados y límite definitivo pendientes.** El límite de 0,55 permite comprobar
si exigir mayor similitud mejora los rechazos sin perder respuestas válidas.
Registre las mediciones aquí y en [resultados.md](evaluacion/resultados.md).
Justifique el límite elegido con los aciertos y errores observados y déjelo en
`config.py` antes de iniciar las conversaciones con participantes.

## Conversaciones en PostgreSQL

1. Cree una base llamada `cameloft` y ejecute en ella
   [01_tabla_conversaciones.sql](sql/01_tabla_conversaciones.sql).
2. En el archivo local `.env`, complete `DATABASE_URL` con los datos de conexión.
   Sustituya los valores de ejemplo y conserve el token de Telegram.

   ```dotenv
   DATABASE_URL=postgresql://usuario:clave@localhost:5432/cameloft
   ```

3. Detenga el bot anterior con Ctrl+C. Con `registro.py` en la carpeta principal,
   ejecute el bot en modo de registro.

   ```bash
   python bot_telegram.py --registrar
   ```

4. Reúna al menos 30 preguntas de cinco personas distintas, por ejemplo seis por
   participante. Las 15 preguntas de evaluación se hacen en consola y quedan fuera.
   En el chat privado cada participante envía `/start`, lee el aviso y escribe
   `/aceptar`. Con `/salir` termina su participación. Al reiniciar el bot se
   solicita nuevamente el consentimiento.
5. Ejecute [02_consultas.sql](sql/02_consultas.sql) y complete la tabla con los
   resultados reales y una frase que explique cada uno.

| Consulta | Resultado | Interpretación |
|---|---|---|
| ¿Qué documentos se citan más? | Pendiente | Identificar el archivo más citado y su frecuencia. |
| ¿Qué porcentaje diario quedó sin respuesta? | Pendiente | Comparar los días según la hora de Colombia. |
| ¿Qué preguntas quedaron sin respuesta? | Pendiente | Distinguir temas externos de vacíos en los documentos. |

Cada registro contiene fecha y hora, un código seudónimo, pregunta, respuesta,
documentos citados, distancia mínima, estado de respuesta y segundos transcurridos.
El código se mantiene por cuenta mientras se conserve el mismo token. La tabla
omite nombres e identificadores de Telegram, pero guarda el texto literal.
Pida a los participantes que eviten datos personales y revise los ejemplos
antes de publicarlos.

## Usar sus propios documentos

1. Suba sus archivos Word o PDF a una carpeta de su Google Drive.
2. Compártala como "Cualquier persona con el enlace".
3. Pegue el enlace en `config.py`, en la línea `CARPETA_DRIVE`.
4. Corra `python indexar.py`.

Comparta solo documentos que puedan ser públicos: quien tenga el enlace puede
leerlos. Dos recomendaciones:

- En Word, use los estilos de título (Título 1, Título 2) en lugar de poner el
  texto en negrita: así el programa sabe dónde empieza cada sección.
- Si sus PDF tienen un pie de página que se repite en todas las hojas, ponga
  ese texto en `PIE_DE_PAGINA` (en `config.py`) para que no se mezcle con el
  contenido.

## Límites que conviene conocer

- El OCR se activa solo si falta texto extraíble en la página. Un encabezado
  seleccionable puede impedir la lectura de una imagen con texto. Revise cifras y nombres.
- Las tablas de un PDF salen una celda por línea y pierden la relación entre
  columnas. Las de Word se conservan mejor.
- Un modelo de 3 o 4 mil millones de parámetros se equivoca a veces, sobre todo
  con cálculos ("¿cuánto costarían dos proyectos con IVA?"). Por eso Cami cita la
  fuente: la respuesta siempre se puede verificar contra el documento.
- En un computador sin tarjeta gráfica, cada respuesta puede tardar entre 10 y
  30 segundos. La primera pregunta tarda más porque Ollama carga el modelo en
  memoria.

## Entrega y video

**Enlace al video pendiente de grabación.** En un máximo de cinco minutos,
los tres integrantes deben mostrar una respuesta de Telegram con su fuente,
una pregunta rechazada, la tabla de evaluación y las tres consultas SQL con
sus resultados. Para el bono, muestren también la pregunta exclusiva del escaneo.

Los tres integrantes deben aportar commits. Verifiquen el acceso al video y
a la carpeta de documentos, concedan acceso al docente si el repositorio es
privado y entreguen un único enlace al repositorio de GitHub.

## Seguridad

- El archivo `.env` no se sube a GitHub: ya está en `.gitignore`. Quien tenga el
  token controla el bot. Si se filtra, en BotFather use `/revoke` para
  invalidarlo y generar uno nuevo.
- Cualquier persona que encuentre el bot en Telegram puede escribirle. Indexe
  solo documentos autorizados para consulta pública. Excluya datos personales,
  contratos ni información interna.
