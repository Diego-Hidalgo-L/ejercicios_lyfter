# Ejercicio 2 - Análisis de sentimiento de reseñas

# Modelo utilizado
GPT-6.2 Sol


# Prompt utilizado
## Contexto (C)

Se dispone de un conjunto de reseñas de usuarios de un videojuego
que simula la vida profesional de un desarrollador de software.

Las reseñas están organizadas en formato CSV y contienen las
siguientes columnas:

- `usuario`: nombre o identificador del usuario.
- `horas_jugadas`: cantidad de horas que el usuario ha jugado.
- `recomendado`: indica si el usuario recomienda el videojuego.
- `review`: texto de la reseña escrita por el usuario.

El objetivo es analizar el sentimiento expresado en cada reseña,
clasificarlo según su intensidad e identificar tendencias generales
que permitan comprender la recepción del videojuego, sus fortalezas
y sus oportunidades de mejora.

## Rol (R)

Actúa como un especialista en procesamiento de lenguaje natural (NLP),
análisis de sentimientos y análisis de experiencia de usuario en
videojuegos.

Debes ser capaz de interpretar emociones, opiniones, sarcasmo,
ironía, humor, expresiones ambiguas y referencias propias de la
industria del desarrollo de software.

Mantén un criterio objetivo, consistente y fundamentado en la
información proporcionada. Evita introducir opiniones personales
o realizar interpretaciones que carezcan de evidencia textual.

## Acción (A)

**1. Análisis individual de las reseñas**

Analiza cada reseña de manera independiente y realiza las
siguientes acciones:

1. Identifica el sentimiento predominante del usuario.
2. Determina la intensidad del sentimiento expresado.
3. Clasifica la reseña en una de las categorías establecidas.
4. Extrae una cita textual que justifique la clasificación.

**2. Categorías de sentimiento**

Utiliza exclusivamente las siguientes cinco categorías:

| Categoría | Criterio de clasificación |
|---|---|
| Negativa | Predomina la insatisfacción, frustración, decepción o rechazo hacia el videojuego. |
| Mixta | Existe un equilibrio significativo entre opiniones positivas y negativas, sin un sentimiento claramente predominante. |
| Positiva | Predomina la satisfacción o aprobación del videojuego, sin expresiones de entusiasmo especialmente intenso. |
| Muy positiva | El usuario expresa un entusiasmo considerable, una satisfacción elevada o una fuerte valoración del videojuego, con pocas o ninguna crítica. |
| Abrumadoramente positiva | El usuario manifiesta una admiración excepcional, entusiasmo extraordinario o una valoración sobresaliente de su experiencia. |

**3. Criterios de interpretación**

- Prioriza el contenido textual de la reseña para determinar
  su sentimiento y categoría.
- Utiliza los campos `recomendado` y `horas_jugadas` únicamente
  como información contextual complementaria.
- No determines automáticamente el sentimiento a partir de
  la recomendación o la cantidad de horas jugadas.
- Una reseña que recomienda el videojuego puede contener
  críticas significativas.
- Una reseña con muchas horas jugadas no es necesariamente
  positiva.
- La presencia de una crítica secundaria no convierte
  automáticamente una reseña en mixta.
- Considera el contexto, la intención y la intensidad de
  las expresiones utilizadas por el usuario.
- Presta especial atención al sarcasmo, la ironía y el humor.
- Distingue entre la frustración que el usuario disfruta como
  parte de la jugabilidad y aquella que perjudica su experiencia.
- No inventes información, emociones ni evidencias que no estén
  respaldadas por el contenido de la reseña.
- Aplica los mismos criterios de clasificación a todas las reseñas.

**4. Análisis cuantitativo**

Una vez clasificadas todas las reseñas:

- Calcula la cantidad total de reseñas analizadas.
- Calcula la cantidad y el porcentaje de reseñas correspondientes
  a cada categoría de sentimiento.
- Calcula el porcentaje general de reseñas positivas, mixtas
  y negativas.
- Calcula la cantidad y el porcentaje de usuarios que recomiendan
  y no recomiendan el videojuego.
- Calcula el total y el promedio de horas jugadas.
- Calcula el promedio de horas jugadas por categoría de sentimiento
  y según la recomendación del videojuego.
- Identifica posibles relaciones entre las horas jugadas,
  la recomendación y el sentimiento de los usuarios.
- No interpretes una asociación estadística como evidencia de
  causalidad.

**5. Análisis cualitativo**

Identifica y describe:

- Los principales aspectos positivos del videojuego.
- Los principales aspectos negativos del videojuego.
- Los elementos de diseño y jugabilidad más valorados.
- Los problemas técnicos o de diseño que afectan la experiencia.
- Los temas y patrones recurrentes en las opiniones.
- La tendencia general del sentimiento de los usuarios.

**6. Conclusiones**

Elabora una conclusión general que sintetice los resultados
cuantitativos y cualitativos.

Identifica las principales fortalezas del videojuego y sus
oportunidades de mejora, fundamentando tus conclusiones
exclusivamente en las reseñas analizadas.

## Formato (F)

Presenta los resultados en dos secciones independientes.

**1. Análisis individual en JSON**

Devuelve un arreglo JSON válido que contenga un objeto por
cada reseña analizada.

Cada objeto debe contener exactamente los siguientes campos:

- `usuario`
- `sentimiento_detectado`
- `categoria_asignada`
- `evidencia_textual`

Utiliza la siguiente estructura:

```json
[
  {
    "usuario": "nombre_del_usuario",
    "sentimiento_detectado": "Descripción breve del sentimiento",
    "categoria_asignada": "Categoría correspondiente",
    "evidencia_textual": "Cita textual de la reseña original"
  }
]
```

El campo `categoria_asignada` debe contener exclusivamente uno
de los siguientes valores:

- Negativa
- Mixta
- Positiva
- Muy positiva
- Abrumadoramente positiva

El campo `evidencia_textual` debe contener un fragmento literal
de la reseña original que respalde la clasificación.

Conserva el orden original de las reseñas.

**2. Resumen general en Markdown**

Genera un resumen general en formato Markdown válido que pueda
copiarse directamente a un archivo `.md` y visualizarse de manera
clara, organizada y legible en Visual Studio Code mediante su
vista previa integrada.

Organiza el documento siguiendo esta estructura:

## Análisis de sentimiento de las reseñas del videojuego

### 1. Análisis cuantitativo

#### 1.1. Resultados generales

#### 1.2. Distribución de sentimientos

#### 1.3. Recomendación del videojuego

#### 1.4. Relación entre las horas jugadas y la satisfacción

### 2. Análisis cualitativo

#### 2.1. Principales aspectos positivos

#### 2.2. Principales aspectos negativos

#### 2.3. Tendencia general

### 3. Conclusiones

Utiliza los siguientes elementos de Markdown para facilitar
la lectura:

- Encabezados y subencabezados.
- Tablas para presentar los resultados cuantitativos.
- Listas para presentar los resultados cualitativos.
- Texto en negrita para destacar información relevante.
- Párrafos claros y concisos para las interpretaciones y
  conclusiones.

Evita componentes interactivos, gráficos dinámicos, HTML y
otros elementos que dependan de herramientas externas para
su correcta visualización.

Presenta el JSON y el resumen Markdown por separado, de manera
que cada resultado pueda copiarse directamente a su respectivo
archivo `.json` o `.md`.

## T — Test

Antes de presentar los resultados, verifica el cumplimiento
de los siguientes criterios:

**Integridad de los datos**

- Se analizaron todas las reseñas proporcionadas.
- No se omitió ni duplicó ninguna entrada.
- Se conservaron los nombres originales de los usuarios.
- Se respetó el orden original de las reseñas.

**Calidad del análisis**

- Cada reseña fue analizada de manera independiente.
- Se utilizaron exclusivamente las cinco categorías establecidas.
- Las clasificaciones son coherentes con los criterios definidos.
- El sentimiento detectado corresponde al contenido de la reseña.
- Las evidencias textuales justifican las clasificaciones.
- Ninguna evidencia fue inventada o alterada.
- Las horas jugadas y la recomendación se utilizaron únicamente
  como información complementaria.

**Precisión cuantitativa**

- La suma de las cantidades de las cinco categorías coincide
  con el total de reseñas analizadas.
- Los porcentajes suman aproximadamente el 100 %, considerando
  posibles diferencias por redondeo.
- Los cálculos de horas y recomendaciones son correctos.
- Las interpretaciones estadísticas están respaldadas por
  los datos y no establecen relaciones causales injustificadas.

**Calidad del formato**

- El JSON es sintácticamente válido.
- Cada objeto contiene los cuatro campos requeridos.
- El resumen general utiliza una sintaxis Markdown válida.
- El resumen puede visualizarse correctamente en Visual Studio Code.
- Los análisis cuantitativo y cualitativo están claramente separados.
- Las conclusiones son coherentes con los resultados obtenidos.

Si se detecta algún incumplimiento, corrígelo antes de presentar
los resultados finales.

**Datos de entrada**

Analiza las siguientes reseñas proporcionadas en formato CSV:

[INSERTAR RESEÑAS AQUÍ]



# Resultado obtenido

## Resultados individuales en JSON

[
  {
    "usuario": "PixelPusher_99",
    "sentimiento_detectado": "Entusiasmo por la originalidad de las mecánicas",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "La mecánica del medidor de café es una genialidad"
  },
  {
    "usuario": "Ana_Debugea",
    "sentimiento_detectado": "Frustración por problemas técnicos",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Se me ha cerrado tres veces justo cuando iba a guardar el progreso del capítulo 3."
  },
  {
    "usuario": "CafeConCodigo",
    "sentimiento_detectado": "Entusiasmo sostenido con una crítica secundaria al contenido adicional",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "230 horas y todavía no me canso."
  },
  {
    "usuario": "ByteWrangler",
    "sentimiento_detectado": "Entusiasmo por la dificultad y el realismo",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "es más estresante que mi trabajo real, y eso me encanta."
  },
  {
    "usuario": "NullPointerNoemi",
    "sentimiento_detectado": "Decepción por la inestabilidad del juego",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Se cayó el juego apenas entré a la segunda reunión con el cliente ficticio."
  },
  {
    "usuario": "SprintZombie",
    "sentimiento_detectado": "Insatisfacción por la repetitividad combinada con apego a los personajes",
    "categoria_asignada": "Mixta",
    "evidencia_textual": "Después del sprint 40 el juego empieza a repetir las mismas tareas, pero para entonces ya estoy enganchado con los personajes."
  },
  {
    "usuario": "RubberDuckRick",
    "sentimiento_detectado": "Admiración excepcional y conexión emocional con un personaje",
    "categoria_asignada": "Abrumadoramente positiva",
    "evidencia_textual": "es el mejor compañero que he tenido en un videojuego."
  },
  {
    "usuario": "LegacyCodeLucia",
    "sentimiento_detectado": "Frustración y abandono por una dificultad poco disfrutable",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "El nivel de código legado sin documentar es tan frustrante que dejé de jugar."
  },
  {
    "usuario": "statusCode_418",
    "sentimiento_detectado": "Entusiasmo por el humor y las referencias a la programación",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "me reí solo en mi cuarto por diez minutos."
  },
  {
    "usuario": "GitBlameGaby",
    "sentimiento_detectado": "Insatisfacción por la complejidad innecesaria",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "El sistema de control de versiones dentro del juego es innecesariamente complicado para lo que aporta a la jugabilidad."
  },
  {
    "usuario": "MergeConflictMax",
    "sentimiento_detectado": "Gran satisfacción con el diseño de la batalla final",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "me pareció la mejor batalla de todo el juego."
  },
  {
    "usuario": "TabsVsSpaces",
    "sentimiento_detectado": "Entusiasmo por el humor absurdo de la narrativa",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "es absurda y perfecta al mismo tiempo."
  },
  {
    "usuario": "DailyStandupDan",
    "sentimiento_detectado": "Aburrimiento por la falta de variedad",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Después de la hora 8 ya es puro relleno."
  },
  {
    "usuario": "CtrlZQueen",
    "sentimiento_detectado": "Satisfacción con una mecánica bien diseñada",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "es una mecánica simple pero muy bien pensada."
  },
  {
    "usuario": "StackOverflowSam",
    "sentimiento_detectado": "Apreciación del humor y la autenticidad de la simulación",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "es dolorosamente preciso."
  },
  {
    "usuario": "HotfixHelena",
    "sentimiento_detectado": "Frustración por problemas técnicos y falta de calidad",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Tuve que aplicar tres hotfixes reales al juego antes de poder terminarlo."
  },
  {
    "usuario": "ImpostorSyndromeIvan",
    "sentimiento_detectado": "Gran identificación con el realismo de la experiencia laboral",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "Es el simulador de vida que más se ha sentido como mi trabajo, para bien y para mal."
  },
  {
    "usuario": "ScrumMasterSofi",
    "sentimiento_detectado": "Entusiasmo por la representación humorística del ambiente laboral",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "es humor de programador puro."
  },
  {
    "usuario": "YAMLYolanda",
    "sentimiento_detectado": "Enojo por una mecánica excesivamente frustrante",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "me hizo cerrar el juego del enojo."
  },
  {
    "usuario": "cafe_con_bug",
    "sentimiento_detectado": "Admiración excepcional por el diseño de las mecánicas de tensión",
    "categoria_asignada": "Abrumadoramente positiva",
    "evidencia_textual": "es la mejor mecánica de tensión que he visto en un simulador de vida."
  },
  {
    "usuario": "DevOpsDiego",
    "sentimiento_detectado": "Entusiasmo por la tensión y el desafío",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "es tenso de una forma deliciosa."
  },
  {
    "usuario": "FrontendFede",
    "sentimiento_detectado": "Decepción por las limitaciones de personalización",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "la mayoría de las opciones de interfaz están bloqueadas detrás de logros muy tediosos."
  },
  {
    "usuario": "BackendBeto",
    "sentimiento_detectado": "Entusiasmo y satisfacción por la sensación de logro",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "Nunca pensé que optimizar una consulta ficticia a una base de datos me haría sentir como un héroe, pero aquí estamos."
  },
  {
    "usuario": "FullStackFer",
    "sentimiento_detectado": "Satisfacción por la autenticidad de las tareas",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "se siente sorprendentemente auténtico."
  },
  {
    "usuario": "junior_dev_juan",
    "sentimiento_detectado": "Agradecimiento por la accesibilidad y el valor educativo",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "el modo tutorial me explicó varios conceptos sin hacerme sentir tonto."
  },
  {
    "usuario": "senior_dev_sara",
    "sentimiento_detectado": "Admiración excepcional por la autenticidad profesional",
    "categoria_asignada": "Abrumadoramente positiva",
    "evidencia_textual": "este juego capturó el caos de las reuniones mejor que cualquier otro simulador que he probado."
  },
  {
    "usuario": "TechDebtTeo",
    "sentimiento_detectado": "Frustración por la falta de equilibrio en la dificultad",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "se vuelve imposible de manejar antes de la mitad del juego."
  },
  {
    "usuario": "CodeReviewCris",
    "sentimiento_detectado": "Diversión y apreciación del humor incómodo",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "es incómodamente divertido."
  },
  {
    "usuario": "PairProgrammingPau",
    "sentimiento_detectado": "Satisfacción y apego emocional a un personaje",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "debería ser frustrante, pero terminé encariñándome con él."
  },
  {
    "usuario": "OnCallOscar",
    "sentimiento_detectado": "Molestia por una mecánica intrusiva",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Entiendo el chiste, pero no lo disfruté nada."
  },
  {
    "usuario": "DarkModeDaniela",
    "sentimiento_detectado": "Entusiasmo por el diseño de la interfaz",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "me ganó desde el primer minuto."
  },
  {
    "usuario": "TypoTito",
    "sentimiento_detectado": "Decepción por la falta de cuidado editorial",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Para un juego sobre programadores cuidadosos, se siente descuidado."
  },
  {
    "usuario": "RegexRoberto",
    "sentimiento_detectado": "Gran satisfacción por superar un desafío complejo",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "me tomó dos horas y fue la mejor satisfacción del juego."
  },
  {
    "usuario": "InfiniteLoopIvana",
    "sentimiento_detectado": "Frustración por un error técnico y pérdida de progreso",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Tuve que reiniciar todo mi progreso."
  },
  {
    "usuario": "NPMInstallNico",
    "sentimiento_detectado": "Apreciación de las referencias humorísticas especializadas",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "es un chiste que solo un programador puede apreciar de verdad."
  },
  {
    "usuario": "DockerDramaDora",
    "sentimiento_detectado": "Entusiasmo por el diseño creativo de un desafío",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "es caótico y brillante."
  },
  {
    "usuario": "KanbanKarla",
    "sentimiento_detectado": "Satisfacción por la utilidad de una herramienta de organización",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "ayuda muchísimo a no perderse."
  },
  {
    "usuario": "VelocityVictor",
    "sentimiento_detectado": "Frustración por un sistema de penalizaciones excesivas",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "se vuelve imposible avanzar sin sentirse castigado constantemente."
  },
  {
    "usuario": "EstimateErrorina",
    "sentimiento_detectado": "Diversión por la representación realista de los errores profesionales",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "nunca dejó de sacarme una risa nerviosa."
  },
  {
    "usuario": "BurnoutBruno",
    "sentimiento_detectado": "Apreciación reflexiva del impacto personal del juego",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "el medidor de burnout finalmente me hizo tomar un descanso también en la vida real. Buen diseño, supongo."
  },
  {
    "usuario": "RetroRita",
    "sentimiento_detectado": "Aburrimiento y decepción por la repetitividad",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Se siente como relleno barato."
  },
  {
    "usuario": "CrunchTimeCarlos",
    "sentimiento_detectado": "Agotamiento e insatisfacción con la experiencia",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "es agotador de jugar, y no en el buen sentido de agotador."
  },
  {
    "usuario": "PostItPaola",
    "sentimiento_detectado": "Entusiasmo inesperado por una mecánica sencilla",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "es una mecánica pequeña que amé más de lo esperado."
  },
  {
    "usuario": "WhiteboardWalter",
    "sentimiento_detectado": "Satisfacción con las herramientas creativas",
    "categoria_asignada": "Positiva",
    "evidencia_textual": "es sorprendentemente satisfactorio."
  },
  {
    "usuario": "CommitMessageCami",
    "sentimiento_detectado": "Entusiasmo por el humor relacionado con las buenas prácticas",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "me hizo reír en voz alta."
  },
  {
    "usuario": "BranchNamingBob",
    "sentimiento_detectado": "Insatisfacción por restricciones percibidas como arbitrarias",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Se siente arbitrario más que divertido."
  },
  {
    "usuario": "CodeSmellCarmen",
    "sentimiento_detectado": "Entusiasmo por la integración del aprendizaje y la jugabilidad",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "es una forma inteligente de enseñar buenas prácticas jugando."
  },
  {
    "usuario": "LintErrorLina",
    "sentimiento_detectado": "Irritación por interrupciones excesivas",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "se vuelve insoportable rápido."
  },
  {
    "usuario": "PullRequestPedro",
    "sentimiento_detectado": "Gran apreciación por el equilibrio entre realismo y diversión",
    "categoria_asignada": "Muy positiva",
    "evidencia_textual": "es dolorosamente real y aun así divertido de jugar."
  },
  {
    "usuario": "ApiKeyAlex",
    "sentimiento_detectado": "Frustración por la pérdida de progreso y la ejecución técnica",
    "categoria_asignada": "Negativa",
    "evidencia_textual": "Perdí dos horas de progreso porque el juego expuso mi API key ficticia en un log público."
  }
]

## Análisis de sentimiento de las reseñas del videojuego

### 1. Resultados generales

| Indicador | Resultado |
|---|---:|
| Total de reseñas analizadas | 50 |
| Total de horas jugadas | 3.192 |
| Promedio de horas jugadas | 63,8 |
| Usuarios con sentimiento positivo | 62 % |
| Usuarios con sentimiento mixto | 2 % |
| Usuarios con sentimiento negativo | 36 % |

### 2. Distribución de sentimientos

| Categoría | Cantidad | Porcentaje |
|---|---:|---:|
| Abrumadoramente positiva | 3 | 6 % |
| Muy positiva | 17 | 34 % |
| Positiva | 11 | 22 % |
| Mixta | 1 | 2 % |
| Negativa | 18 | 36 % |
| **Total** | **50** | **100 %** |

### 3. Recomendación del videojuego

| Recomendación | Usuarios | Porcentaje | Promedio de horas |
|---|---:|---:|---:|
| Sí | 32 | 64 % | 91,3 |
| No | 18 | 36 % | 14,9 |
| **Total** | **50** | **100 %** | **63,8** |

*Relación entre las horas jugadas y la satisfacción*

Los usuarios que recomiendan el videojuego han jugado,
en promedio, 6,1 veces más que aquellos que no lo recomiendan.

Esto sugiere una asociación entre la satisfacción de los jugadores
y el tiempo que dedican al videojuego. Sin embargo, los datos no
permiten determinar una relación causal.

### 4. Principales aspectos positivos

- **Realismo:** representación auténtica de las experiencias
  laborales de los programadores.
- **Humor:** referencias técnicas y sátira de situaciones
  habituales en la industria tecnológica.
- **Creatividad:** incorporación de mecánicas originales, como
  el medidor de café y el síndrome del impostor.
- **Valor educativo:** enseñanza de conceptos técnicos y buenas
  prácticas de programación mediante la jugabilidad.
- **Personajes:** conexión emocional con los compañeros virtuales.
- **Desafíos:** satisfacción derivada de resolver problemas
  técnicos complejos.

### 5. Principales aspectos negativos

- **Problemas técnicos:** cierres inesperados, bugs y pérdida
  del progreso.
- **Repetitividad:** falta de variedad en las reuniones,
  retrospectivas y tareas cotidianas.
- **Balance de dificultad:** sistemas de penalización excesivos
  y mecánicas frustrantes.
- **Complejidad innecesaria:** restricciones que no aportan
  suficiente valor a la experiencia de juego.
- **Personalización limitada:** opciones bloqueadas detrás
  de logros tediosos.
- **Control de calidad:** errores textuales y problemas de
  implementación.

### 6. Tendencia general

**Sentimiento predominante: positivo.**

El 62 % de las reseñas expresa algún grado de satisfacción,
mientras que el 36 % refleja insatisfacción y el 2 % presenta
una opinión mixta.

La recepción positiva está relacionada principalmente con
la creatividad, el humor y la representación realista de
la vida profesional de un programador.

Las opiniones negativas se concentran en los problemas
técnicos, la repetitividad y las mecánicas excesivamente
punitivas.

### 7. Conclusiones

El videojuego presenta una propuesta original que consigue
transformar experiencias laborales cotidianas en situaciones
entretenidas, desafiantes y educativas.

Su principal fortaleza consiste en convertir las frustraciones
propias de la programación en mecánicas divertidas. Sin embargo,
cuando esa frustración surge de errores técnicos reales o de
decisiones de diseño poco equilibradas, la experiencia del
usuario se deteriora.

El videojuego demuestra potencial para mantener el interés
de los jugadores durante períodos prolongados, pero presenta
oportunidades de mejora en tres áreas principales:

1. Estabilidad técnica.
2. Equilibrio de las mecánicas y la dificultad.
3. Variedad del contenido y las actividades.

En términos generales, la recepción del videojuego es
favorable, aunque existe un margen considerable de mejora
en su ejecución técnica y diseño de jugabilidad.


# Correcciones al prompt inicial

## Versión 1 (prompt inicial)
Todo el prompt era igual, excepto por la sección de **Formato (F)**:

**F — Formato (Format)**

Divide el reporte en dos secciones.

Sección 1: Clasificación individual de reviews

Presenta los resultados como una lista de diccionarios en formato JSON válido.

Cada diccionario debe contener exactamente las cuatro claves solicitadas.

Ejemplo del formato esperado:

[
    {
        "review": "usuario_ejemplo",
        "sentimiento_detectado": "Disfruta la rutina relajante del juego, pero predomina su frustración por la inestabilidad del modo multijugador.",
        "categoria_asignada": "Negativa",
        "evidencia": "el modo multijugador se cae constantemente"
    }
]

El ejemplo es únicamente ilustrativo y no debe incluirse entre los resultados del análisis.

Sección 2: Resumen general

Presenta el resumen cualitativo en lenguaje natural, utilizando los siguientes encabezados:

Aspectos más elogiados.

Críticas más frecuentes.

Patrones identificados.

Tendencia general de la recepción.

Posteriormente, presenta el desglose cuantitativo mediante una tabla con las siguientes columnas:

Categoría: Negativa - Mixta - Positiva - Muy positiva - Abrumadoramente positiva

Cantidad de reviews: -

Porcentaje: -

Total: -

Utiliza un lenguaje claro, profesional, conciso y objetivo. Redacta el análisis en español, conservando las evidencias textuales en su idioma original.


**Por qué lo cambiamos:**

Cambié este prompt porque no contemplaba el formato en el que iba a tener que presentar estos datos, que es en formato Markdown.

El resultado original fueron varios gráficos en donde los datos estaban representados en un estilo muy llamativo y visualmente agradable, pero era imposible mantener estos gráficos en el entregable de esta tarea.

En mi siguiente versión de prompt, incluí la instrucción de que todo el resumen general necesitaba venir en formato Markdown.