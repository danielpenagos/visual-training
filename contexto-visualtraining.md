# terapia-visual: contexto para Claude Code

## Estado actual

- **No existe código todavía.** El proyecto en Claude no tiene archivos, documentos ni versiones previas; se empieza desde cero.
- La única fuente de requisitos es la descripción del proyecto. Todo lo que no viene de ahí está marcado abajo como *propuesta* o *pregunta abierta*.

## Objetivo

Aplicación web táctil para una niña de 8 años con dificultades de dislexia. Sirve para practicar el reconocimiento de la orientación correcta de letras y números. Es un ejercicio de apoyo en casa: no diagnostica ni reemplaza el trabajo con un profesional.

## Requisitos definidos

1. **Tablero** con varias filas de caracteres: letras del alfabeto y números del 1 al 9.
2. **Algunos caracteres aparecen al revés**, elegidos al azar (por ejemplo, la Q o el 3).
3. **Al tocar un carácter, este da la vuelta.**
4. **Botón grande "Terminar"** en la parte inferior.
5. **Al terminar se evalúa** cuántos caracteres quedaron al revés y se da una **calificación**.

## Decisiones técnicas tomadas

- HTML puro y JavaScript, sin servidor ni backend.
- Se sirve de forma estática desde un bucket de S3.
- Pensada para dispositivos con pantalla táctil.

## Preguntas abiertas (confirmar con el usuario)

Cada una trae una propuesta para no bloquear el desarrollo. Ninguna está decidida.

| Tema | Pregunta | Propuesta |
|---|---|---|
| Tipo de volteo | ¿"Al revés" es espejo horizontal, de cabeza o ambos? | Solo espejo horizontal |
| Letras | ¿Mayúsculas, minúsculas o ambas? ¿Incluye la Ñ? | Mayúsculas y minúsculas, con Ñ |
| Tamaño | ¿Cuántas filas y columnas? | 5 filas x 6 columnas |
| Dificultad | ¿Qué proporción sale volteada? ¿Habrá niveles? | Cerca del 35 %, sin niveles al inicio |
| Calificación | ¿Nota, porcentaje o estrellas? | Estrellas y número de aciertos |
| Revisión | ¿Se muestran los errores al terminar? | Sí, resaltados, con opción de corregirlos |
| Historial | ¿Se guardan los resultados? | No en la primera versión |
| Dispositivo | ¿Tableta, celular o ambos? | Ambos, con prioridad a tableta |

## Puntos que pueden dañar el ejercicio

**Caracteres simétricos.** Con espejo horizontal, estos se ven iguales o casi iguales: `A H I M O T U V W X Y 8`. Si uno se marca como volteado, la niña no puede notarlo y perdería puntos injustamente. Pueden aparecer en el tablero, pero nunca volteados ni contados en la calificación. El `1` depende de la fuente.

- Candidatos a voltear: `B C D E F G J K L N Ñ P Q R S Z 2 3 4 5 6 7 9 10`.
- Si se usa giro de 180°, la lista cambia: `H I N O S X Z 8` quedan iguales, y `6/9` y `M/W` se convierten en otro carácter válido.

**Minúsculas b, d, p, q.** Una `b` en espejo es una `d`, así que sin una referencia no se puede saber si está al revés. Si se incluyen, hace falta otra mecánica (por ejemplo, mostrar un modelo).

**Parecidos en espejo.** `E` y `3`, o `S`, `2` y `5`, pueden confundirse según la fuente. Hay que revisarlos visualmente con la fuente elegida.

**Calificación.** Si solo se cuentan los que quedaron al revés, dejar todo sin tocar puede dar una nota alta. Propuesta:

- `inicialesVolteados`: caracteres que empezaron al revés.
- `corregidos`: de esos, los que terminaron bien.
- `dañados`: los que empezaron bien y terminaron al revés.
- `puntaje = max(0, corregidos - dañados) / inicialesVolteados`

Al generar el tablero, garantizar que haya al menos un carácter volteado.

## Propuesta de implementación

- Un solo `index.html` con CSS y JavaScript integrados, sin dependencias externas ni CDN.
- Modelo de cada ficha: `{ caracter, volteable, volteadaAlInicio, volteadaAhora }`.
- Volteo con `transform: scaleX(-1)` y una transición corta. Tocar de nuevo la devuelve.
- Cada ficha es un `<button>` de mínimo 56 px, con buen espacio alrededor.
- Fuente sin serifa, grande y clara; fondo suave y buen contraste.
- `touch-action: manipulation` para evitar el zoom por doble toque.
- Respetar `prefers-reduced-motion`.
- Las filas muestra caracteres aleatorios, no muestran textos o palabras con algun sentido. En la primera version solo se deben mostrar caracteres individuales.
- Las etiquetas accesibles no deben revelar cuáles están al revés.
- No recopilar datos personales de la niña.

## Criterios de aceptación

- [ ] Abre directamente desde el archivo y desde S3, sin errores en consola.
- [ ] Cada partida genera un tablero distinto, con al menos un carácter volteado.
- [ ] Ningún carácter simétrico cuenta como volteado.
- [ ] Un toque voltea la ficha; un segundo toque la devuelve.
- [ ] "Terminar" siempre es visible o fácil de alcanzar en celular y tableta.
- [ ] No tocar nada da puntaje 0; corregir todo sin dañar nada da el máximo.
- [ ] Después del resultado se puede jugar de nuevo.

## Código existente

Ninguno.

## Instrucción inicial para Claude Code

> Lee este documento. Confirma conmigo las preguntas abiertas de tipo de volteo, letras y calificación. Luego crea `index.html` con la primera versión, cumpliendo los requisitos y los criterios de aceptación, y dime cómo probarla en local y subirla a S3. Has las pruebas que necesites y las iteraciones que necesites para completar la primera versión sin interacción humana.