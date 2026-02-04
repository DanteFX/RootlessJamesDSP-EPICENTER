Epicenter Simulator (Synthesis Edition)
Versión:1.0 Plataforma: JamesDSP (EEL2) Autores: @DanteFX

📋 Descripción
Este script es un restaurador de bajos digital diseñado para simular el efecto de procesadores de hardware legendarios (como The Epicenter).

A diferencia de las versiones anteriores que utilizaban "Pitch Shifting" (bajar el tono de la muestra), esta versión utiliza Síntesis Sub-armónica pura. El script "escucha" la señal entrante, detecta la frecuencia fundamental y genera una nueva onda sintetizada una octava más abajo. Esto garantiza:

Cero "glitches" o artefactos de audio.

Bajos mucho más limpios y sólidos.

Sin retardo (latencia) por buffers.

🎛️ Guía de Controles (Sliders)
1. Frecuencia Detección (LPF)
Rango: 30Hz - 150Hz

Función: Define qué frecuencias de la música original activarán el efecto.

Recomendación: Ajústalo entre 80Hz y 100Hz. Si lo pones muy bajo, el efecto casi no se activará. Si lo pones muy alto, podría intentar sintetizar voces graves.

2. Octavas Abajo
Opciones: 1, 2 o 3.

Función:

1: La configuración estándar. Genera el bajo justo una octava abajo.

2: Sub-bajo profundo (tipo terremoto). Requiere subwoofers grandes.

3: Frecuencias infra-sónicas (experimental).

3. Volumen Sub-Bajo
Función: Controla la mezcla de la señal sintetizada (Wet) antes de la amplificación final.

4. Drive / Empuje (¡Importante!)
Función: Es un multiplicador de ganancia de salida (x1 a x50).

¿Por qué es necesario? Al filtrar la onda cuadrada sintetizada para suavizarla, se pierde mucha energía. Este control recupera ese volumen.

Uso: Súbelo sin miedo hasta que el bajo tenga la presencia deseada.

5. Volumen Original
Función: Controla el volumen de la música original (Dry). Bájalo si quieres escuchar solo el efecto sintético.

6. Tono del Sub (Cuerpo)
Rango: 30Hz - 150Hz

Función: Es un filtro de paso bajo (LPF) aplicado a la onda generada.

Valores Bajos (~40Hz): Bajo muy suave, profundo y redondo (menos audible, más vibración).

Valores Altos (~90Hz): Bajo con más "golpe" y armónicos, más audible en altavoces normales.

🛠️ Instalación
Asegúrate de tener JamesDSP instalado (versión compatible con scripts EEL2).

Copia el código del script en un nuevo archivo con extensión .eel.

Ejemplo: epicenter.eel

Coloca el archivo en la carpeta de scripts de JamesDSP:

Android: /storage/emulated/0/JamesDSP/scripts/

Linux: ~/.config/jamesdsp/scripts/

Abre JamesDSP, ve a "Scripting Engine", selecciona el script y actívalo.

⚠️ Solución de Problemas
Problema: No escucho el efecto.

Asegúrate de que la música tenga algo de bajo original.

Sube el slider Drive (Empuje) a 30 o más.

Sube la Frecuencia de Detección a 100Hz.

Asegúrate de que el Tono del Sub no esté demasiado bajo (<40Hz) si tus altavoces no pueden reproducir esas frecuencias.

Problema: El bajo suena distorsionado/cuadrado.

Baja el slider Tono del Sub para filtrar más los armónicos y hacerlo más redondo.

Reduce un poco el Drive.

Disfruta de los bajos.
