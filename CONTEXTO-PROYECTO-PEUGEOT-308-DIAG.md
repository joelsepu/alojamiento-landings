# Proyecto: Diagnóstico y configuración Peugeot 308 T9 (2019)

> Documento de contexto para arrancar el proyecto en una sesión/repositorio nuevo.
> Resume todo lo hablado sin quitar detalles técnicos.

---

## 1. El objetivo del usuario

Crear una **aplicación propia** para su coche con la que pueda:
- Conectarse al coche por un conector OBD.
- Trabajar a nivel **básico, medio y profundo**.
- Leer y borrar averías, ver datos en vivo, hacer mantenimiento.
- **Telecodificar / configurar** (personalizar) el coche: NAC (pantalla/sistema multimedia) y BSI (caja central).
- Llevar un **mantenimiento exhaustivo** e historial del vehículo.

Aspiración: tener capacidades equivalentes a Diagbox / software avanzado de Stellantis, en lo que sea posible.

---

## 2. El coche

- **Modelo:** Peugeot 308 **T9** (segunda generación).
- **Año:** 2019.
- **Sistema multimedia:** NAC (con seguridad reforzada respecto a modelos anteriores).
- **Motor:** *(PENDIENTE de confirmar por el usuario — p. ej. 1.5 BlueHDi 130, 1.2 PureTech 130…)*.
- **Cambio:** *(PENDIENTE de confirmar)*.

---

## 3. El problema del "online" (clave)

- El usuario constata que **Diagbox**, en su versión, exige **conexión al servidor de Stellantis (online)** para muchas configuraciones: hace falta cuenta y **tokens de pago**.
- Confirmado al investigar: en **Diagbox V9** (época del 308 T9 de 2019), **codificar BSI y NAC está bloqueado en modo offline a propósito**. Varios usuarios de 308 T9 lo confirman: el BSI no se deja codificar sin servidor, y el NAC pide token de Peugeot.
- **Punto esencial:** ese bloqueo es de la **aplicación Diagbox**, NO del coche. El coche responde por CAN como cualquier PSA. Lo que Stellantis controla es su propio software y el catálogo de configuraciones válidas.
- Por eso existen **proyectos abiertos** que hablan con el coche **directamente**, saltándose Diagbox, y por tanto **sin servidor, sin tokens y sin internet**.

---

## 4. El conector (hardware)

- Un **ELM327 normal** usa los pines **6 y 14** del OBD y se queda casi solo en el motor.
- En los **PSA de esta época (308 T9)**, el diagnóstico del resto de centralitas va por los **pines 3 y 8** (CAN diag).
- Opciones de conector:

| Opción | Qué es | Para qué sirve |
|---|---|---|
| **Arduino / ESP32 + transceptor CAN** (recomendado) | Placa barata (~10-20 €). Es el "cable traductor" entre móvil/PC y coche. Lo que usan los proyectos abiertos. Se cablea a pines 3/8 | Leer, codificar NAC/BSI **offline**, con desbloqueo seed-key |
| **vLinker FS / OBDLink SX** (USB) | Adaptadores de calidad | Diagnóstico y datos; para pines 3/8 hay que adaptar cableado |
| **PSA-COM Bluetooth** (clon Lexia) | Dongle barato | Básico; cobertura dudosa en coches tan nuevos |

- **Aclaración importante:** el **Arduino NO es un ordenador potente**. Es solo el conector/traductor (equivalente a la caja VCI de Diagbox). La inteligencia (menús, seguridad, copias) está en la app.

---

## 5. El "desbloqueo" seed-key (por qué funciona offline)

Antes de permitir escribir, la centralita del coche pide autenticación:
1. Pides permiso → la centralita manda un número (**seed / semilla**).
2. Devuelves la respuesta correcta calculada a partir de ese número (**key / llave**), **en menos de 5 segundos**.
3. Si acierta, deja escribir. (Sesiones tipo 2701/2703; clave incorrecta devuelve `7F2713`.)

**Ese cálculo semilla→llave se hace en el momento, en local, SIN internet ni servidor de Stellantis.** Por eso se puede telecodificar offline.

---

## 6. Proyectos abiertos de referencia (la base)

- **`ludwig-v/arduino-psa-diag`** — Sketch Arduino: envía tramas UDS/KWP por CAN a coches PSA/Stellantis. Hace el intercambio seed-key.
- **`Barracuda09/PyPSADiag`** — App en Python que manda tramas de diagnóstico por CAN (incluye algoritmo seed-key).
- **`dragouf/PSA-Arduino-NAC-RCC`** — Configuración de NAC/RCC estilo Diagbox vía Arduino.
- **`plagu-fin/stellantis-config-messer`** — App Windows de telecodificación estilo Diagbox sobre ese firmware: desbloqueo automático, lectura-antes-de-escribir, copias automáticas, decodificación de DTC.

Idea: construir la app **sobre este trabajo abierto**, añadiendo la capa de seguridad y usabilidad.

---

## 7. Decisión de plataforma: móvil vs ordenador

- Un móvil **no permite hacer menos** que un ordenador: el límite lo ponen el conector y lo que se sepa de cada centralita.
- **Propuesta "móvil primero" con conector ESP32 (wifi):**
  1. El conector se enchufa al OBD y crea su propia red wifi.
  2. El móvil se conecta y abre la app en el navegador.
  3. Funciona en **Android, iPhone y ordenador**, sin tienda de apps ni internet.
  4. Las comprobaciones de seguridad y la secuencia de escritura pueden ir **dentro del conector**, para que un corte de wifi/llamada no deje una operación a medias.
- **Android vs iPhone:** Android permite Bluetooth, wifi y normalmente USB, e instalar apps directamente. iPhone está mucho más limitado (Bluetooth clásico y USB restringidos; instalar app propia es engorroso). Con el conector wifi (ESP32), ambos valen.
- **Plataforma elegida:** *(PENDIENTE — Android o iPhone)*.

---

## 8. Dónde se ejecuta / reparto de trabajo

- Esta asistencia (Claude Code) corre **en la nube**, en un contenedor remoto. **No puede tocar el coche** (sin USB/Bluetooth/wifi al Arduino).
- **Reparto:**
  - *Claude (nube):* programa toda la app y el simulador, crea el repo, sube código, investiga.
  - *Usuario (local):* ejecuta la herramienta en su portátil/móvil contra el coche y pasa los **registros** (mensajes CAN) para ir afinando.

---

## 9. Seguridad (reglas del proyecto)

- Empezar siempre en **solo lectura**.
- Antes de cada cambio: **copia del valor original**, confirmación, verificación y opción de **deshacer**.
- Escribir con el coche **parado** y la **batería estable**.
- **Zonas excluidas** (no tocar): airbag, frenos/ABS, llaves e inmovilizador, cuentakilómetros, anulación de anticontaminación.
- Riesgo real: una escritura mala en NAC o BSI puede dejar esa centralita inservible.

---

## 10. Avisos honestos

- Son proyectos de la **comunidad**, no oficiales. No todo funciona en toda versión de centralita.
- El algoritmo seed-key y los mapas de configuración del NAC/BSI **concretos del coche** hay que **verificarlos** contra el vehículo real.
- **No iguala a Diagbox en todo:** actualizar firmware de centralitas y algunas operaciones protegidas siguen necesitando el servidor oficial. Lo que sí se iguala es la **telecodificación** (la mayor parte de lo que la gente quiere personalizar).

---

## 11. Plan de trabajo propuesto

1. **App + simulador** del coche (probar sin coche ni riesgo).
2. Conexión real en **lectura** e **inventario** de centralitas y versiones.
3. **Copia completa** de la configuración y comparación con Diagbox.
4. Funciones de **mantenimiento** (reset intervalos, test de actuadores, borrar DTC).
5. **Personalización** paso a paso, empezando por algo inofensivo del NAC.
6. **Libro de mantenimiento**: kilómetros, averías, piezas, avisos.

---

## 12. Decisiones y pendientes

- **Repositorio:** crear uno **nuevo y privado**, p. ej. `peugeot-308-diag` (NO mezclar con el repo actual, que es de "landings de alojamiento").
- **Primer paso sin dependencias:** la app + simulador se pueden empezar ya.
- **Pendiente del usuario:**
  1. Motor y tipo de cambio del 308.
  2. Android o iPhone.
  3. ¿Monta él mismo el conector Arduino/ESP32, o prefiere comprar uno (vLinker/OBDLink)? Con comprado hay que elegir modelo que llegue a pines 3/8.
  4. Las 3-4 configuraciones que quiere personalizar primero.

---

## 13. Fuentes consultadas

- ludwig-v/arduino-psa-diag — https://github.com/ludwig-v/arduino-psa-diag
- Barracuda09/PyPSADiag — https://github.com/Barracuda09/PyPSADiag
- dragouf/PSA-Arduino-NAC-RCC — https://github.com/dragouf/PSA-Arduino-NAC-RCC
- plagu-fin/stellantis-config-messer — https://github.com/plagu-fin/stellantis-config-messer
- NAC telecoding necesita token — https://www.peugeotforums.com/threads/nac-telecoding.361637/
- Telecoding vía Arduino — https://www.peugeotforums.com/threads/telecoding-via-arduino.367318/
- Diagbox V9 online / tokens — https://frenchcarforum.co.uk/forum/viewtopic.php?t=80393
