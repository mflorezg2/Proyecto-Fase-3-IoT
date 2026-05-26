# MVP — Prueba de Concepto · Sistema IoT de trazabilidad vehicular (PuertoRaizal)

Este MVP simula los rastreadores sTag LoRa, publica sus posiciones por MQTT,
evalúa las geocercas y muestra los vehículos moviéndose en un mapa en vivo.
Todo corre en tu computador, gratis, sin hardware.

Arquitectura del MVP (espejo de la del documento):

    [Node-RED: simula sTags]  ->  [Mosquitto: broker MQTT]  ->  [Node-RED: geocercas]  ->  [Mapa en vivo]
         capa de percepción          capa de aplicación           lógica de negocio        visualización

---

## QUÉ DEBES DESCARGAR

Solo necesitas UNA cosa: Docker Desktop. Él se encarga de bajar Mosquitto y Node-RED por ti.

1. Descarga Docker Desktop (gratis):
   - Windows / Mac:  https://www.docker.com/products/docker-desktop/
   - Linux:          https://docs.docker.com/desktop/install/linux/
2. Instálalo y ábrelo (debe quedar corriendo el ícono de la ballena).

Eso es todo lo que se descarga manualmente. No instales Mosquitto ni Node-RED a mano.

---

## DÓNDE PONER ESTOS ARCHIVOS

Descomprime/copia esta carpeta `poc-puertoraizal` donde quieras (ej. tu Escritorio).
Adentro debe quedar así:

    poc-puertoraizal/
    ├── docker-compose.yml          <- levanta todo
    ├── flujo-node-red.json         <- el flujo que vas a importar
    ├── mosquitto/
    │   └── config/
    │       └── mosquitto.conf      <- config del broker
    └── node-red-data/              <- se crea solo al arrancar (datos de Node-RED)

NO muevas los archivos de su sitio: las rutas internas dependen de esta estructura.

---

## CÓMO LEVANTARLO (3 pasos)

### Paso 1 — Arrancar los servicios
Abre una terminal DENTRO de la carpeta `poc-puertoraizal` y ejecuta:

    docker compose up -d

La primera vez tarda 1-3 min (descarga las imágenes). Cuando termine, ya están corriendo
el broker MQTT y Node-RED.

### Paso 2 — Instalar el nodo del mapa
1. Abre el navegador en:  http://localhost:1880
2. Menú (arriba a la derecha, las tres rayas)  ->  "Manage palette"  ->  pestaña "Install".
3. Busca:  node-red-contrib-web-worldmap
4. Click en "Install". Espera a que termine.

### Paso 3 — Importar el flujo
1. En Node-RED: Menú  ->  "Import".
2. Click en "select a file to import"  ->  elige el archivo `flujo-node-red.json` de esta carpeta.
3. Click "Import".  El flujo aparece en el lienzo.
4. Click en el botón rojo "Deploy" (arriba a la derecha).

¡Listo! El simulador arranca solo cada 3 segundos.

---

## CÓMO VERLO FUNCIONANDO

- Mapa en vivo (lo principal):   http://localhost:1880/worldmap
  Verás los vehículos moverse. Si uno sale de su zona, su ícono se pone ROJO.

- Alertas de geocerca:  en Node-RED, panel "debug" de la derecha, aparecen los mensajes
  "ALERTA geocerca: ... salio de Zona X".

- Tráfico MQTT (opcional): demuestra que los mensajes pasan por el broker. En la terminal:

    docker exec -it poc-mosquitto mosquitto_sub -t "puertoraizal/tags/#" -v

  Verás las tramas JSON (deviceEUI, lat, lon, timestamp) llegando en tiempo real.

---

## PARA EL VIDEO / ENTREGA

Graba la pantalla mostrando:
1. El mapa con los vehículos moviéndose (http://localhost:1880/worldmap).
2. Un ícono poniéndose rojo al salir de su zona + la alerta en el panel debug.
3. (Opcional) La terminal con `mosquitto_sub` mostrando las tramas MQTT.

Eso cubre los 2 puntos de la Parte 6:
- Definir el esquema de prueba (este montaje simulado).
- Documentar la prueba y los resultados (capturas + métricas).

---

## APAGAR / REINICIAR

- Apagar:        docker compose down
- Reiniciar:     docker compose restart
- Ver estado:    docker compose ps

---

## NOTA METODOLÓGICA (importante para el informe)

Esta PoC valida empíricamente el PLANO DE DATOS y la LÓGICA DE APLICACIÓN:
flujo sensor -> MQTT -> geocercas -> mapa/alertas en tiempo real (cubre RF1, RF2, RF4).

NO valida por simulación las propiedades físicas del hardware: precisión GNSS 3-5 m,
autonomía de batería 5 años, certificación IP67 ni el alcance RF de LoRaWAN. Esas
quedan sustentadas por especificación de fabricante (datasheets), no por este montaje.
Declarar esta distinción en el documento es lo correcto y suma rigor.
