# Yaheyl Huaroto

**Soporte TI y automatización en Windows** · Lima, Perú · [LinkedIn](https://www.linkedin.com/in/yaheylhy)

Trabajo en soporte corporativo y soy egresado de Ingeniería de Sistemas e Informática de la UTP. Cuando editaba video, recibía grabaciones en hasta 20 tarjetas de memoria por semana. Quería descargar dos tarjetas a la vez, saber qué archivos faltaban y revisar el material antes de moverlo. De ahí salieron dos de las herramientas que presento aquí.

## Ocho casos de uso

| Proyecto | Qué resolví | Resultado documentado |
| --- | --- | --- |
| **Transcripción local con GPU** | Convertí videos de clase en texto que puedo buscar y relacionar con el audio original. | Una clase de 1 h 30 min 32 s se procesó en 5 min 39 s. La segunda, de 1 h 42 min 15 s, en 6 min 19 s. |
| **Importador de microSD** | Separé los procesos de copia para que un lector pueda continuar si el otro se bloquea. | 142 pruebas automatizadas superadas. En una copia física de un AVI de 450 MiB, la huella SHA-256 coincidió con la original. |
| **Organizador de videos** | Generé inventarios por fecha y persona antes de aplicar las reglas de cambio de nombre en Excel. | El informe sumó 2 min 54 s de seis clips sintéticos y conservó intactos los archivos. |
| **IA Clases** | Combiné transcripciones y material visual en documentos con referencias a la clase. | En dos documentos, el prototipo pasó de cumplir por completo 19 de 35 criterios a cumplir 26. Nueve quedaron parciales. |
| **Volímetro** | Relacioné la salida de Windows con la perilla de mi amplificador y el perfil de mis audífonos. | La simulación pasó de 78 a 85 dB SPL al cambiar la posición de la perilla. Es una estimación sin calibración acústica. |
| **Recuperador de datos** | Prioricé los documentos y las fotos al copiar un disco de otra PC. La copia se puede reanudar. | 56 comprobaciones superadas en seis escenarios simulados. |
| **Zac HY** | Integré la captura del audio de Windows y su envío por AirPlay en un panel de la bandeja del sistema. | Confirmé la reproducción en mi HomePod mini. La latencia sigue sin medirse. |
| **SpotifyToTidal** | Adapté la sincronización a Windows y separé los favoritos de las listas personales y las listas espejo. | El 6 de diciembre de 2026 procesé 43 listas. El informe registró 3.138 temas disponibles y 116 pendientes. |

## Dos decisiones de diseño

**Proteger una lista antes de actualizarla.** En dos ejecuciones, TIDAL omitió canciones al responder. El sincronizador detuvo la escritura para evitar eliminaciones por error. En las listas personales existentes solo añade temas que faltan.

**Distinguir silencio de voz baja.** El transcriptor llegó a repetir «Gracias» 175 veces en una grabación casi muda. Añadí un control previo que descartó ese audio y, en otra prueba, conservó ocho segmentos de voz baja para su revisión. Los tiempos de proceso de las clases miden velocidad y la precisión se evalúa por separado.

## Formación

Egresado de Ingeniería de Sistemas e Informática de la Universidad Tecnológica del Perú (UTP).

<details>
<summary>Redes y ciberseguridad · 3</summary>

| Año | Formación | Entidad | Tipo y duración |
| --- | --- | --- | --- |
| 2025 | CCNA · Fundamentos de Conmutación, Enrutamiento y Redes Inalámbricas | Cisco Networking Academy · UTP | Curso |
| 2025 | Gestión de Amenazas Cibernéticas | Cisco Networking Academy · UTP | Curso |
| 2025 | Introducción a la Ciberseguridad | Cisco Networking Academy | Curso |

</details>

<details>
<summary>Programación, datos e IA · 6</summary>

| Año | Formación | Entidad | Tipo y duración |
| --- | --- | --- | --- |
| 2026 | Desarrollo con IA · Programa con Agentes | BIG school | Jornadas de iniciación · 6 h |
| 2026 | Gestión en Base de Datos en Python | CHIPTEC | Curso · 18 h |
| 2025 | Inteligencia Artificial y Aprendizaje Automático con Python | CHIPTEC | Curso · 18 h |
| 2025 | Procesamiento de Imágenes con Python OpenCV | CHIPTEC | Curso · 18 h |
| 2025 | Domina Python y Conquista el Mundo de los Datos | Universidad Tecnológica del Perú | Taller |
| 2024 | Power BI Profesional SST | ING Consultores Perú | Diploma · 120 h académicas |

El diploma de Power BI comprende cinco módulos.

- Introducción a Power BI SST
- Indicadores de gestión SST en Power BI
- Modelamiento de datos en Power BI
- Visualización de datos en Power BI
- Fórmulas DAX Power BI avanzado en SST

</details>

<details>
<summary>Gestión, seguridad y medio ambiente · 5</summary>

| Año | Formación | Entidad | Tipo y duración |
| --- | --- | --- | --- |
| 2026 | Sistemas Integrados de Gestión | Gestión Integral HQSE · Instituto Superior de Calidad y Prevención de Riesgos Laborales | Especialización · 140 h académicas |
| 2024 | Supervisor en Seguridad, Salud Ocupacional y Medio Ambiente | Gestión Integral HQSE · Colegio de Ingenieros del Perú, Consejo Departamental de Apurímac | Especialización · 120 h académicas |
| 2023 | Cercos Eléctricos | Electrotech · Colegio de Ingenieros del Perú, Consejo Departamental de Apurímac | Curso · 36 h académicas |
| 2021 | Introducción de Materiales Peligrosos | Gestión Integral HQSE | Seminario · 6 h académicas |
| 2021 | Introducción a la Gestión de Seguridad y Salud en el Trabajo | Gestión Integral HQSE | Seminario · 6 h académicas |

</details>

## Cómo ver el portafolio

Descarga [index.html](./index.html) y ábrelo en un navegador. Los filtros, las comparaciones y las seis capturas funcionan sin conexión. Cada botón **Ver caso** abre el detalle del proyecto. Solo LinkedIn necesita internet.

Este repositorio contiene la presentación web. Las aplicaciones, sus ejecutables y sus datos de trabajo son privados.

Zac HY utiliza un motor adaptado de *airplay2-sender-cpp*. SpotifyToTidal es una adaptación de software bajo AGPL-3.0.
