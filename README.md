# Instancias de prueba — Tesis mTSP-SBM / mTSP-SBM-T

Repositorio con las instancias y matrices de tiempo y distancia en Concepción utilizadas para los experimentos computacionales de la tesis de Ingeniería Civil Industrial (Universidad San Sebastián).

## Archivos incluidos
* `Instancia_consolidada`: instancia completa (depósito `0` y clientes `1–147`) junto con sus matrices origen-destino.
* `Instancia_1`: subconjunto correspondiente a los clientes `1–36` (más depósito `0`).
* `Instancia_2`: subconjunto correspondiente a los clientes `37–83` (más depósito `0`).
* `Instancia_3`: subconjunto correspondiente a los clientes `84–115` (más depósito `0`).
* `Instancia_4`: subconjunto correspondiente a los clientes `116–147` (más depósito `0`).

## Estructura de `Instancia_consolidada`
* **`Nodos_Unificados`**: listado de 148 nodos (depósito en el nodo `0` y clientes `1–147`) con dirección, ventanas de tiempo (`e_i`, `l_i` en formato `HH:MM` y en minutos desde las `08:00`), tiempo de servicio (`s_i`, en minutos), `tipo_cliente` (`reparto`, `recogida`, `deposito`) e `id_nodo_global`.
* **`Tiempos_Segundos`**: matriz $148 \times 148$ de tiempos de viaje en **segundos**.
* **`Distancias_Metros`**: matriz $148 \times 148$ de distancias viales en **metros**.
