
<img src="logo.png" alt="Logo MUIB" width="180" align="right" />
<br>
<br>

# ¡Al Plato! — Proyecto Unity Robótica 

*Desarrollado por: Ana Virginia Castillo, Natalia León, Tatiana Montoya, Rodrigo Marco, Iván Mamolar — Universidad de Alicante (MUIB)*

¡Al Plato! es un serious game 2D diseñado para la rehabilitación del miembro superior utilizando un robot UR10 en control de admitancia. Durante la partida, el paciente desplaza el plato moviendo el efector final del robot (o el ratón en modo simulado) para atrapar los ingredientes necesarios y completar distintas recetas, evitando los elementos incorrectos. El juego se divide en tres niveles de dificultad creciente, en los que aumentan tanto la resistencia física del robot (amortiguamiento c) como la exigencia cognitiva y de reflejos.

<p align="center">
  <img src="alplato.png" alt="Portada ¡Al plato!" width="700">
</p>

El repositorio contiene un pequeño vídeo (`AlPlato.mp4`) donde se muestra el funcionamiento del juego y el efecto del control de admitancia en los distintos niveles (algunas partes está aumentada la velocidad para que no sea tan pesado de ver).

## Niveles de dificultad

El juego cuenta con tres niveles que el terapeuta puede seleccionar y ajustar manualmente según la evolución del paciente:
- **Nivel 1:** amortiguamiento bajo, ritmo lento y sin importar el orden.
- **Nivel 2:** resistencia media, mayor velocidad y más ingredientes incorrectos.
- **Nivel 3:** máxima resistencia, ritmo rápido y obligatorio seguir el orden de la receta.

| Nivel | c (N·s/m)* | Velocidad | Frecuencia aparición | Incorrectos | Tiempo objetivo | Orden |
| :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | 20 | Lenta (170 px/s) | 2.6 s | 25 % | 90 s | No importa |
| 2 | 40 | Media (250 px/s) | 2.1 s | 30 % | 75 s | No importa |
| 3 | 60 | Alta (330 px/s) | 1.8 s | 45 % | 90 s | Sí importa |

*\*En todos m = 10 kg*

- El terapeuta puede cambiar c de cada nivel desde el menú, para conseguir mayor resistencia.
- Además un límite de seguridad: la partida termina sola a 2,5 veces el tiempo objetivo para no fatigar al paciente.

## **Cómo abrirlo**

Hace falta **Unity 6** (6000.0 LTS o posterior), instalado desde Unity Hub y descargar la carpeta que se encuentra en OneDrive ya que el tamaño es muy grande para subirlo a github y a la entrega de Moodle.
- Enlace: https://universidaddeburgos-my.sharepoint.com/:f:/g/personal/imr1010_alu_ubu_es/IgA9r_yg7P95RIl7AJI_hDPoAe90v8hO_mBmxnFJJwDkm90?e=tjq6Ji

**Opción A: abrir la carpeta como proyecto**
  1. Unity Hub → Add → Add project from disk → elegir la carpeta `AlPlato_Unity`.
  2. Abrirlo con Unity 6. La primera vez tarda unos minutos porque crea `Library/` y `ProjectSettings/`.
  3. Pulsar Play. El juego se monta solo en cualquier escena, sin arrastrar nada.

**Opción B: meterlo en un proyecto que ya creado**
  1. Crear un proyecto nuevo con la plantilla 2D o seleccionar uno ya creado y copiar dentro la carpeta `Assets/AlPlato`.

> [!WARNING]
> Es posible que aparezca algún *warning* de *Package Manager* al probarlo en otros dispositivos; en ese caso, basta con ignorarlo y pulsar el botón **Dismiss**.

## **Controles**
- **Modo ratón (simulado)**: el cursor “tira” del asa como si fuera la mano. También valen las flechas o WASD. Sirve para probar y grabar el vídeo sin robot.
- **Modo Robot UR10**: el plato sigue la posición real del efector final que llega por UDP.
- **`P`** pausa 
- **`Esc`** vuelve al menú.

## Datos que se guardan
En `%USERPROFILE%\AppData\LocalLow\DefaultCompany\<proyecto>\Sesiones` :

- **`resumen_partidas.csv`**: una fila por partida (paciente, fecha, modo, nivel, c, receta, tiempo, errores, puntos, estrellas).
- **`trayectoria_<paciente>_<fecha>_N<nivel>.csv`**: posición del asa, fuerza y posición del plato cada 20 ms, más los eventos (`acierto:tomate`, `error:platano`, `fuera_de_orden:queso`...).

Los CSV usan `;` como separador, así que Excel los abre directamente.



## Estructura

- **`Assets/AlPlato/`**
  - `Scripts/JuegoAlPlato.cs` — lógica del juego, menú, evaluación inicial y resultados.
  - `Scripts/Datos.cs` — ingredientes, recetas, niveles y configuración.
  - `Scripts/FuentesMovimiento.cs` — ratón con admitancia simulada y robot por UDP.
  - `Scripts/RegistroSesion.cs` — CSV de resultados y trayectorias.
  - `Scripts/UIConstructor.cs` — utilidades de interfaz.
  - `Scripts/Sonidos.cs` — efectos sintetizados.
  - `Scripts/Editor/ImportadorSprites.cs` — importación de sprites en Unity.
  - `Resources/Sprites/*.png` — ingredientes, plato, estrellas y logo.
- **`Herramientas/`**
  - `generar_sprites.ps1` — vuelve a generar los PNG de los ingredientes.
  - `puente_ur3_udp.py` — puente de ejemplo UR10 ↔ Unity.
