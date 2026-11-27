# PRESENTACION AGUSTIN BENAVENTE
## Archivos del Programa
<img width="292" height="414" alt="Captura de pantalla 2026-11-27 142544" src="https://github.com/user-attachments/assets/0b7472dc-1089-435b-8ce4-c6c7514bec15" />

Para cumplir con los requisitos de modularizarían y distribución de tareas dividí el proyecto en una serie de archivos .c y .h cuya función voy a explicar a continuación: 
### main.c :
main siembra rand() con time(NULL), abre la ventana de Raylib desactivando ESC como tecla de salida directa, apunta a 60 FPS, inicializa App, ejecuta app_frame mientras la ventana esté abierta y app.quit sea falso, y al terminar libera la memoria con app_free y cierra la ventana con CloseWindow.
                                                                                                                                                                                                                                                                                                          
                                                                                                                                                                                                                                                                                                        
<img width="640" height="257" alt="Captura de pantalla 2026-11-27 143457" src="https://github.com/user-attachments/assets/6dbb0f67-ffb1-46ac-b1db-a4ede8093d11" />

### Common.h:
<img width="426" height="257" alt="Captura de pantalla 2026-11-27 144037" src="https://github.com/user-attachments/assets/43289b8e-b3a5-4514-bbd9-59dfcd8b0444" />

Guarda los limites absolutos de  varias variables mediante defines ademas de los valores por defecto de las mismas

### ui.h y ui.c: 
<img width="985" height="811" alt="Captura de pantalla 2026-11-27 144335" src="https://github.com/user-attachments/assets/1df0ea87-8c8c-497e-8e94-ac3e30408cb1" />

<img width="830" height="558" alt="Captura de pantalla 2026-11-27 144323" src="https://github.com/user-attachments/assets/cd1a7a06-3d25-46db-9837-adf9668cb0c0" />

Encapsulan todo el renderizado y los controles de raylib —botones, inputs, texto y tableros— garantizando que el tablero de ataque nunca muestre información oculta del rival.

### histoy.h y histoy.c:
<img width="708" height="815" alt="Captura de pantalla 2026-11-27 144552" src="https://github.com/user-attachments/assets/0f4ffcd2-1506-44ab-b036-af9159d8a277" />

<img width="685" height="332" alt="Captura de pantalla 2026-11-27 144603" src="https://github.com/user-attachments/assets/53534219-7564-44cf-97a8-b9b379ae3fe6" />

Almacena en memoria dinámica los resultados y estadísticas de cada partida y los persiste en historial.txt para poder consultarse incluso después de cerrar y reabrir el juego

### scenario.h y scenario.c:
<img width="678" height="477" alt="Captura de pantalla 2026-11-27 144901" src="https://github.com/user-attachments/assets/94b8a462-4f8e-4966-a090-9f7c247adafd" />

<img width="709" height="713" alt="Captura de pantalla 2026-11-27 144854" src="https://github.com/user-attachments/assets/b88b5e0d-5235-4e44-9b98-8cb090f39b2a" />

Gestiona tableros no cuadrados o cuadrados de 8x8 a 16x16 con islas, carga escenarios predefinidos, valida que entre toda la flota estándar de 5 barcos y persiste los escenarios creados en escenarios.txt.

### board.c y board.h:

<img width="569" height="760" alt="Captura de pantalla 2026-11-27 145238" src="https://github.com/user-attachments/assets/68493b38-88d3-4672-b5be-35e47b1bdf52" />

<img width="1043" height="765" alt="Captura de pantalla 2026-11-27 145230" src="https://github.com/user-attachments/assets/83e7dfb4-54d2-4621-bd76-e8f4db041a01" />

Modela el tablero y sus reglas de ubicación. No usan raylib, así que son lógica pura

### screen_editor.c:
<img width="1054" height="611" alt="Captura de pantalla 2026-11-27 145449" src="https://github.com/user-attachments/assets/7be60971-f30b-4b5a-9829-40dfca9e2426" />

<img width="981" height="856" alt="Captura de pantalla 2026-11-27 145929" src="https://github.com/user-attachments/assets/d2b55a93-c7b1-435f-8222-3b8ea2660243" />


Es la pantalla del editor de escenarios (requisito 4 del enunciado). Dibuja con raylib y usa scenario.c para validar y guardar. Se organiza en cuatro funciones:

-screen_editor(App *a) es la pantalla en sí, que se dibuja y se procesa en cada frame

-validate llama a scn_fleet_fits, que usa la búsqueda con retroceso de board.c para ver si entran los 5 barcos estándar (17 casillas). Si no entran, muestra el motivo, como pide el enunciado. Valida siempre la flota completa, aunque en la configuración haya tipos desactivados

-save guarda el escenario

-load_index copia un escenario existente al editor, junto con su nombre.

### screen_game.c: 
<img width="1041" height="732" alt="Captura de pantalla 2026-11-27 150010" src="https://github.com/user-attachments/assets/68c3ec74-b0a7-497c-a1e4-4025d9f80024" />
<img width="831" height="744" alt="Captura de pantalla 2026-11-27 150025" src="https://github.com/user-attachments/assets/97cb875d-3111-4176-ba9d-e61ede99f418" />

screen_game.c contiene todo lo que ocurre desde que apretás "Jugar" hasta que termina la partida. Dibuja con raylib y delega las reglas a game.c. Se divide en cinco bloques:

-Pantalla de cambio (screen_transition, go_transition, begin_play)

-Despliegue (screen_deploy, finish_deploy, next_unplaced)

-Partida (screen_play, play_action, describe_new, draw_panel, draw_summary)

-Registro (record_game)

-Pantalla final (screen_end)

### screen_menu.c:
<img width="865" height="816" alt="Captura de pantalla 2026-11-27 150518" src="https://github.com/user-attachments/assets/2bd66d0a-44de-4c59-9a2d-2dea06ee3de5" />
<img width="1001" height="836" alt="Captura de pantalla 2026-11-27 150526" src="https://github.com/user-attachments/assets/7a9500f9-cda0-41ef-848a-0a8388c4d79d" />

Agrupa tres pantallas: el menú principal, la configuración y el historial. Solo se ocupa de la presentación, porque las reglas están en game.c y los datos en history.c y scenario.c.

### app.c y app.h:
<img width="1094" height="685" alt="Captura de pantalla 2026-11-27 150757" src="https://github.com/user-attachments/assets/42b11796-7cb9-4e1e-85a1-63d59f24bf06" />

<img width="1088" height="695" alt="Captura de pantalla 2026-11-27 150808" src="https://github.com/user-attachments/assets/ef10b79c-dc4d-4452-9b14-327c76089d84" />

Son el centro de la aplicación: guardan el estado global y deciden qué pantalla se dibuja en cada momento. No contienen reglas del juego ni dibujan nada propio

### ai.h y ai.c:

<img width="789" height="278" alt="Captura de pantalla 2026-11-27 151057" src="https://github.com/user-attachments/assets/55d2f70b-f67c-48b5-a04a-d8c30353b441" />
<img width="923" height="765" alt="Captura de pantalla 2026-11-27 151038" src="https://github.com/user-attachments/assets/d28505f5-26ba-4d35-9e2f-953d2a45f3ff" />

ai.h y ai.c contienen la inteligencia artificial del modo IA vs Player. No usan raylib y solo trabajan con información que un jugador humano también podría ver

## Partes del código destacadas: 

#### La Inteligencia Artificial y sus niveles de dificultad: 

-Dificultad facil:

<img width="771" height="229" alt="Captura de pantalla 2026-11-27 151550" src="https://github.com/user-attachments/assets/0b13c39e-fb6a-4935-97fa-734094d96658" />

-Dificultad normal:

Consiste en dos fases, la fase 1 es Cazar, se ejecuta cuando no hay impactos pendientes, osea no esta en proceso de hundir un barco y  simplemente hace un tiro al azar pero con paridad

<img width="260" height="280" alt="chess-board-background-design-black-260nw-1453370771" src="https://github.com/user-attachments/assets/77ee3ceb-8a34-482a-a47b-32170a9939cf" />

La fase 2 es la de rematar y se activa cuando hay un impacto abierto, ósea ya se acertó una de las casillas de un barco pero todavía no se lo hundió

<img width="950" height="491" alt="Captura de pantalla 2026-11-27 152320" src="https://github.com/user-attachments/assets/918b4a9a-21b8-402f-9773-83e153735bcd" />

target_cell tiene dos criterios, en este orden de prioridad:

a) Prolongar una línea.

Si dos impactos abiertos son contiguos, ya se conoce la orientación del barco.
La IA recorre la fila o columna hasta el extremo del tramo tocado y dispara a la casilla siguiente.
Si ese extremo está bloqueado (agua, borde o isla), prueba el extremo opuesto.
Esta regla tiene prioridad sobre la otra: si hay una línea en cualquier parte del tablero, se usa.

b) Probar las vecinas.

Si hay un solo impacto abierto, no se sabe la orientación del barco.
La IA junta las vecinas ortogonales (arriba, abajo, izquierda y derecha) que sean válidas, y elige una al azar.
Si hay varios impactos sueltos, junta las vecinas de todos.

-Dificultad dificil:

Se basa en una idea: un barco tiene que estar en algún lado. Si enumero todas las formas posibles de ubicar los barcos que siguen a flote, las casillas cubiertas por más ubicaciones son las más probables.

<img width="981" height="854" alt="Captura de pantalla 2026-11-27 152726" src="https://github.com/user-attachments/assets/882cd6ee-7257-4813-8adb-67958aeb1476" />

<img width="977" height="758" alt="Captura de pantalla 2026-11-27 152736" src="https://github.com/user-attachments/assets/ae55402d-56de-4e1f-a1e3-86d1f8ed836f" />

<img width="812" height="226" alt="Captura de pantalla 2026-11-27 152743" src="https://github.com/user-attachments/assets/f84c3c51-a52c-452f-87ac-b661ae931913" />

Paso 0: preparar datos

ruled[][] marca casillas descartadas por el radar.
score[][] guarda la puntuación de cada casilla, empezando en 0.
lens[] junta las longitudes de los barcos que todavía no se hundieron.
anyOpen cuenta los impactos abiertos.

Paso 1: descartar con radar en 0. Para cada lectura con count == 0, todas las casillas del 3×3 se marcan en ruled. Si el radar dijo que no hay ningún segmento ahí, esas casillas están vacías, y no se las vuelve a considerar como lugar posible ni como blanco.

Paso 2: mapa de densidad. Para cada longitud de barco restante, cada casilla de inicio y cada orientación (horizontal o vertical), prueba si esa ubicación es posible:

Cada casilla debe existir, no ser isla y no estar descartada.
Una casilla sin disparar sirve.
Una casilla con impacto abierto también sirve, pero se cuenta (hc).
Una casilla con agua, agua automática o un impacto de barco hundido invalida la ubicación.

Cada ubicación válida suma un peso a las casillas sin disparar que cubre:

Si no cubre ningún impacto, vale 1.
Si cubre impactos, vale 25 × hc²: 25 con un impacto, 100 con dos, 225 con tres.

Paso 3: bonus por radar positivo. Para cada lectura con count > 0:

known es cuántos impactos hay ya dentro de ese 3×3.
unknown es cuántas casillas válidas quedan.
Si count - known > 0, sigue habiendo segmentos sin descubrir, y cada casilla válida del área recibe 60 × (count - known) / unknown.

Reparte "los segmentos que faltan" entre las casillas donde pueden estar, y así el radar orienta la búsqueda aunque no diga cuáles son.

Paso 4: decidir si usar radar. Usa radar solo si se cumplen tres condiciones:

Le quedan usos.
No hay impactos abiertos (está buscando, no rematando).
La memoria no está llena.

Entonces evalúa cada centro posible que no haya escaneado antes y suma el score de las casillas válidas de su 3×3. Escanea el centro de mayor suma. En la práctica, usa los radares al principio, cuando más información aportan.

Paso 5: disparar. Si no usó radar, elige la casilla válida y no descartada con mayor puntuación. Para los empates usa muestreo de reserva: cada empatado tiene la misma probabilidad de ser elegido, así que no es predecible. Si por alguna razón no queda candidato, cae a pick_random.

