# Estación de temperatura y humedad con ESP32 y ESPHome

En este laboratorio montas un ESP32 que mide temperatura y humedad con un DHT22, las muestra en una pantalla OLED y las envía a Home Assistant. Si la temperatura baja de un umbral, que puedes cambiar desde Home Assistant, la cifra parpadea.

El fichero terminado está en [temperature.yaml](../temperature/temperature.yaml). Los pasos de abajo lo construyen por partes, para que puedas probar cada una antes de seguir.

## Qué necesitas

- Una placa ESP32 DevKit (`esp32dev`) y un cable USB de datos.
- Un sensor DHT22.
- Una pantalla OLED SSD1306 de 128x64 con conexión I2C. La de este tutorial tiene las 16 filas de arriba en amarillo y el resto en azul.
- Cables y, si quieres, una protoboard.
- Un ordenador con Python 3 y una red WiFi de 2,4 GHz.
- Home Assistant en la misma red.

## Paso 1: instalar ESPHome

En la terminal (macOS o Linux):

```bash
python3 -m venv esphome-venv
source esphome-venv/bin/activate
pip install esphome
esphome version
```

El laboratorio se probó con ESPHome 2026.12.1. Cada vez que abras una terminal nueva, repite la línea `source`.

## Paso 2: cablear

Haz las conexiones con la placa desconectada del USB.

| Componente | Pin del componente | Pin del ESP32 |
|---|---|---|
| DHT22 | VCC | GPIO18 |
| DHT22 | DATA | GPIO4 |
| DHT22 | GND | GND |
| OLED | VCC | 3V3 |
| OLED | GND | GND |
| OLED | SDA | GPIO21 |
| OLED | SCL | GPIO22 |

El sensor se alimenta desde GPIO18 en lugar del pin de 3V3, y por eso más adelante hay que encender esa salida por software.

Si tu DHT22 viene suelto, con cuatro patillas y sin plaquita, pon una resistencia de 10 kΩ entre VCC y DATA. Los módulos de tres pines suelen traerla montada.

## Paso 3: crear los secretos

Crea una carpeta `temperature` y, dentro, un fichero `secrets.yaml`:

```yaml
wifi_ssid: "nombre-de-tu-red"
wifi_password: "clave-de-tu-red"
ap_password: "una-clave-para-ota"
api_encryption_key: "clave-generada"
```

La clave de la API son 32 bytes en base64. Puedes generarla así:

```bash
openssl rand -base64 32
```

`ap_password` es la contraseña que protege las actualizaciones por WiFi.

No subas este fichero a git. Añade `secrets.yaml` a tu `.gitignore`.

## Paso 4: configuración base y primera carga

En la misma carpeta, crea `temperature.yaml`:

```yaml
substitutions:
  dispositivo: environment-station-1
  habitacion: "office"

esphome:
  name: ${dispositivo}
  friendly_name: "${habitacion}-climate"

esp32:
  board: esp32dev
  framework:
    type: esp-idf

logger:

# reboot_timeout: 0s evita que la placa se reinicie cada 15 minutos
# cuando no hay WiFi o Home Assistant (por ejemplo, en un apagón).
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
  reboot_timeout: 0s

api:
  encryption:
    key: !secret api_encryption_key
  reboot_timeout: 0s

ota:
  - platform: esphome
    password: !secret ap_password
```

Conecta la placa por USB y ejecuta, desde la carpeta `temperature`:

```bash
esphome run temperature.yaml
```

Elige el puerto serie cuando lo pregunte. La primera compilación tarda varios minutos. Si no aparece ningún puerto, prueba otro cable (algunos solo cargan) o instala el driver del chip USB de tu placa, normalmente CP210x o CH340.

Al terminar, los logs deben mostrar que se ha conectado a tu WiFi. A partir de aquí puedes desconectarla del ordenador, alimentarla con cualquier cargador USB y subir los cambios por WiFi:

```bash
esphome run temperature.yaml --device environment-station-1.local
```

## Paso 5: leer el sensor

Añade al final del fichero:

```yaml
# Alimenta el sensor desde GPIO18.
switch:
  - platform: gpio
    pin: GPIO18
    id: alimentacion_dht
    internal: true
    restore_mode: ALWAYS_ON

sensor:
  - platform: dht
    pin: GPIO4
    model: DHT22
    update_interval: 60s
    temperature:
      name: "Temperature"
      id: temp
    humidity:
      name: "Humidity"
      id: hum
```

Sube el cambio. Cada minuto verás en los logs algo así:

```text
[S][sensor]: 'Temperature' >> 20.1 °C
[S][sensor]: 'Humidity' >> 53 %
```

Si no salen valores, revisa los tres cables del DHT22.

## Paso 6: mostrar los datos en la pantalla

Añade el bus I2C, las fuentes y la pantalla:

```yaml
i2c:
  sda: GPIO21
  scl: GPIO22
  scan: true
  frequency: 400kHz

font:
  - file: "gfonts://Roboto"
    id: titulo
    size: 12
    glyphs: " ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyzÑñáéíóú0123456789"
  - file: "gfonts://Roboto"
    id: valores
    size: 20
    glyphs: " 0123456789.-°C%"

# La franja superior (16 píxeles) es amarilla y el resto azul.
display:
  - platform: ssd1306_i2c
    model: "SSD1306 128x64"
    address: 0x3C
    update_interval: 500ms
    lambda: |-
      it.print(64, 0, id(titulo), TextAlign::TOP_CENTER, "${habitacion}");
      if (isnan(id(temp).state) || isnan(id(hum).state)) {
        it.print(64, 28, id(valores), TextAlign::TOP_CENTER, "--");
        return;
      }
      it.printf(64, 16, id(valores), TextAlign::TOP_CENTER, "%.1f °C", id(temp).state);
      it.printf(64, 40, id(valores), TextAlign::TOP_CENTER, "%.0f %%", id(hum).state);
```

La primera vez ESPHome descarga la fuente Roboto, así que el ordenador necesita internet. Cada fuente incluye solo los caracteres que aparecen en `glyphs`. Si cambias `habitacion` y usas un guion o un paréntesis, añádelo ahí.

Tras subirlo, la pantalla muestra `office` arriba y los dos valores debajo. Mientras no haya lectura verás `--`. Si se queda en negro, busca en los logs la línea `Found device at address` y comprueba que la dirección sea `0x3C`. Si hay ruido en la imagen, quita la línea `frequency: 400kHz`.

## Paso 7: umbral y parpadeo

Primero, añade el número que se podrá ajustar desde Home Assistant:

```yaml
# Umbral de temperatura baja, ajustable desde Home Assistant.
number:
  - platform: template
    name: "Low temperature threshold"
    id: umbral_temp
    entity_category: config
    unit_of_measurement: "°C"
    mode: box
    min_value: 5
    max_value: 35
    step: 0.5
    initial_value: 20
    optimistic: true
    restore_value: true
```

Después, dentro del `lambda` de la pantalla, sustituye la línea que escribe la temperatura (la que termina en `id(temp).state);`) por esto, respetando el sangrado:

```cpp
      // Por debajo del umbral, la temperatura parpadea (1 s invertida, 1 s normal).
      Color color_temp = COLOR_ON;
      if (id(temp).state < id(umbral_temp).state && (millis() / 1000) % 2 == 0) {
        it.filled_rectangle(0, 16, 128, 24);
        color_temp = COLOR_OFF;
      }
      it.printf(64, 16, id(valores), color_temp, TextAlign::TOP_CENTER, "%.1f °C", id(temp).state);
```

La pantalla no puede cambiar de color, porque cada fila tiene el suyo de fábrica. El aviso consiste en iluminar el fondo de la temperatura y escribir la cifra en oscuro, alternando cada segundo.

## Paso 8: añadirlo a Home Assistant

1. Ve a Ajustes > Dispositivos y servicios.
2. Home Assistant suele detectar la placa solo. Si no, añade la integración ESPHome e indica `environment-station-1.local`.
3. Cuando pida la clave de cifrado, pega el valor de `api_encryption_key`.

En el dispositivo aparecen la temperatura, la humedad y, dentro de Configuración, "Low temperature threshold".

## Paso 9: probar el aviso

Pon el umbral por encima de la temperatura actual, por ejemplo 25 si estás a 20. La cifra debe empezar a parpadear. Vuelve a bajarlo y se quedará fija. El valor se conserva aunque reinicies la placa.
