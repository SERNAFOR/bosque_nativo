# Metodología

Repositorio `bosque_nativo` · versión auditada `477600b6ea` · 2026-12-27 · auditoría hecha con IA (Claude), sin revisión de otra persona.

Se adaptó a código el método de `analisis_leyes`, que comprueba citas entre normas.

| En `analisis_leyes` | En esta auditoría |
|---|---|
| Cada cita se registra con su posición exacta | Cada referencia (import, ruta, variable, llamada a la API) se registra con archivo y línea |
| Lean comprueba que el destino existe en el corpus | Un programa comprueba que el destino existe en el repositorio |
| Los estados mecánicos no son conclusiones jurídicas | Una alerta del programa no es un hallazgo |
| Se lee origen y destino: se confirma o se descarta | Igual, y además se busca lo que el programa no ve: reglas, contratos y datos que se contradicen |
| La evidencia es literal o el informe no se publica | Igual: se comparó cada evidencia con el archivo de la versión auditada |

No se replicó el motor Lean: sus demostraciones son sobre coordenadas de artículos y no aportan sobre código.

## Alertas del programa

0 alertas. Son puntos por leer, no errores.


## Qué se revisó

- README.md y .gitattributes: es todo el repositorio, leído completo

## Qué no se revisó

- Nada: no hay código, datos ni configuración que revisar

## Alertas descartadas

Ninguna.
