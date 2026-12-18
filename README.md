# Ribbonflora: maqueta de la sesión de IA

Esta carpeta contiene una maqueta estática de la interfaz del asistente Ribbonflora. Reproduce el diseño de la captura de pantalla: barra lateral, encabezado, una conversación con dos preguntas y sus respuestas con fuente, y los estados de error, aviso de límites y salida a una persona.

No hay modelo de IA conectado. Los botones y el campo de texto son visuales y no envían nada.

## Archivos
 
```
ribbonflora-maqueta/
├── index.html            → chat "Horarios de sesiones"
├── README.md             → este documento
├── css/
│   └── styles.css        → apariencia (colores, tamaños, espacios, disposición)
└── pages/
    └── inscripciones.html → chat "Inscripciones"
```

## Cómo ejecutarla

1. Crea una carpeta y guarda `index.html`, `styles.css` y `README.md` dentro.
2. Abre `index.html` con doble clic. Se abre en el navegador.

No necesitas servidor, instalación ni dependencias. Funciona sin conexión, salvo por el emoji y las fuentes del sistema.

## Idea de la maqueta

La maqueta busca replicar el aspecto y la estructura de la captura, no la lógica del asistente. Sirve para:

- Revisar el diseño con el equipo antes de programar.
- Mostrar cómo se ven los estados de respuesta, error y aviso.
- Tener una base de HTML y CSS que luego se conecte a un modelo real.

## Cómo está organizado el HTML

El archivo `index.html` tiene tres partes principales:

| Parte | Clase principal | Qué muestra |
|---|---|---|
| Barra lateral | `.sidebar` | Logo, botón "Nueva conversación", lista de recientes, aviso "Estás hablando con una IA" y botón "Iniciar sesión" |
| Encabezado | `.topbar` | Etiqueta "Asistente con IA", botón "Chat temporal" y selector de tema |
| Conversación | `.chat` | Burbujas, respuestas, tarjetas de error y aviso, y la salida a una persona |
| Campo de texto | `.composer-wrap` | Caja de escritura, botón de enviar y nota de advertencia |

Dentro de `.chat` los mensajes aparecen en este orden:

1. Burbuja del usuario (`.row.user` → `.bubble-user`): la pregunta.
2. Respuesta del asistente (`.assistant`): avatar, nombre, texto, lista, fuente y botones de opinión.
3. Estados especiales: error (`.card.error`), aviso de límites (`.card.warn`) y salida a una persona (`.handoff`).

Para agregar otra respuesta, copia un bloque `.assistant` existente y cambia el texto. Para agregar otra pregunta, copia un bloque `.row.user`.

## Cómo está organizado el CSS

El archivo `styles.css` se lee en este orden:

1. **Variables (`:root`):** colores de la marca, fondo, bordes y estados. Cambiar un color aquí lo cambia en toda la maqueta.
2. **Reset:** quita márgenes y rellenos por defecto.
3. **Barra lateral, encabezado y conversación:** tamaños, separaciones y disposición.
4. **Tarjetas y botones:** estilos para error, aviso, salida a una persona y botones.
5. **Campo de texto:** la caja inferior y su nota.
6. **Responsive (`@media`):** en pantallas de menos de 760 px oculta la barra lateral y apila las sugerencias.

## Limitaciones

- **Sin lógica:** no hay JavaScript. Los botones de opinión, "Nueva conversación" y "Enviar" no hacen nada.
- **Textos redactados para la maqueta:** el mensaje de error, el aviso de límites y la salida a una persona no vienen de la captura. Deben revisarse con el equipo.
- **Contenido de fuentes:** las fuentes son ejemplos de Wikipedia. El aviso habla de "documentos oficiales", así que hay que decidir cuál de las dos cosas se mantiene.
- **Logo aproximado:** el ícono de planta es un SVG sencillo. Para usar el logo real, reemplaza el `<svg>` del `.brand-mark` por tu archivo de imagen.
- **Revisión visual pendiente:** la comparación con la captura se hizo leyendo el código, no abriéndolo en un navegador. Conviene verificarla en pantalla.

## Próximos pasos para conectar un modelo

1. Reemplazar el campo de texto por un formulario que envíe la pregunta a un backend.
2. Renderizar cada respuesta con el texto, la lista y la fuente que devuelva el modelo.
3. Guardar la conversación en el historial de "Recientes".
4. Manejar los errores reales (sin conexión, sin fuente, fuera de alcance) con las tarjetas ya diseñadas.
