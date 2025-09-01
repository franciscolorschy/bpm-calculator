# Calculadora de BPM

Una aplicación web simple que calcula los clicks por minuto (BPM) basándose en los últimos clicks del usuario, e incluye un metrónomo para practicar ritmos específicos.

## Características

- **Botón clickeable**: Interfaz intuitiva con un botón grande y atractivo
- **Cálculo en tiempo real**: Muestra los BPM instantáneamente después del segundo click
- **Configuración personalizable**: El usuario puede elegir cuántos clicks promediar (2-10)
- **Ventana deslizante**: Mantiene solo los últimos clicks configurados para un cálculo preciso
- **Feedback visual**: Cambio de colores según la velocidad de clicks:
  - Verde: BPM bajo (< 60)
  - Naranja: BPM medio (60-120)
  - Rojo: BPM alto (> 120)
- **Historial de BPM**: Muestra los últimos 10 BPM calculados para cada intervalo individual con tiempo del intervalo
- **Metrónomo integrado**: Reproduce sonidos a un BPM específico para practicar
- **Diseño moderno**: Interfaz con gradientes y efectos de cristal

## Cómo usar

### Calculadora de BPM
1. Configura cuántos clicks quieres promediar (2-10) en la sección "Configuración"
2. Haz click en el botón "¡Haz Click!"
3. Después del número mínimo de clicks, verás los BPM calculados
4. Continúa haciendo clicks para mantener el cálculo actualizado
5. Revisa el historial de BPM en la sección inferior

### Metrónomo
1. Ingresa el BPM deseado en el campo de entrada (30-300 BPM)
2. Haz click en "▶ Iniciar" para comenzar el metrónomo
3. Haz click en "⏹ Detener" para parar el metrónomo
4. El botón cambiará de color y tendrá una animación cuando esté activo

### Configuración
- **Clicks para promediar**: Controla cuántos clicks consecutivos se usan para calcular el BPM
  - Más clicks = BPM más estable pero menos responsivo
  - Menos clicks = BPM más responsivo pero menos estable

### Historial
- Muestra los últimos 10 BPM calculados para cada intervalo individual
- Cada entrada muestra el BPM y el tiempo del intervalo entre paréntesis
- Formato: "120 BPM (0.50s)"
- El BPM más reciente aparece destacado
- Los colores indican la velocidad (verde/naranja/rojo)
- Se actualiza automáticamente con cada nuevo click (después del primer click)

## Cómo funciona

### Calculadora
La aplicación registra el tiempo exacto de cada click y calcula el intervalo promedio entre clicks consecutivos. Luego convierte este intervalo a BPM usando la fórmula:

```
BPM = 60000 / intervalo_promedio_en_milisegundos
```

El número de intervalos promediados depende de la configuración del usuario:
- Con 2 clicks: 1 intervalo
- Con 3 clicks: 2 intervalos
- Con 4 clicks: 3 intervalos
- Y así sucesivamente...

### Metrónomo
Utiliza la Web Audio API para generar tonos sinusoidales a la frecuencia especificada. El intervalo entre sonidos se calcula como:

```
intervalo_ms = 60000 / BPM_deseado
```

## Tecnologías utilizadas

- HTML5
- CSS3 (con gradientes y efectos modernos)
- JavaScript ES6+ (con clases)
- Web Audio API (para el metrónomo)

## Archivos del proyecto

- `index.html` - Archivo principal de la aplicación 