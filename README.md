# sqlscrips

---

## 🔧 Historial de Cambios

### 2026-12-01 — Revisión y validación del Punto 4 (SPs y Funciones)

Se realizó una auditoría completa de los **Procedimientos Almacenados** y **Funciones Definidas por el Usuario** definidos en `02_Indices_Procedimientos_Triggers.sql`, con pruebas de ejecución sobre datos reales.

#### ✅ Verificaciones realizadas

| Objeto | Tipo | Estado |
|--------|------|--------|
| `usp_RecargarTarjeta` | Procedimiento Almacenado | ✔️ Funcional |
| `usp_ValidarPasaje` | Procedimiento Almacenado | ✔️ Funcional |
| `usp_AsignarTurno` | Procedimiento Almacenado | ✔️ Corregido (ver abajo) |
| `fn_CalcularSaldoTarjeta` | Función Escalar | ✔️ Funcional |
| `fn_DiasVencimientoLicencia` | Función Escalar | ✔️ Funcional |
| `fn_TotalPasajerosLinea` | Función Escalar | ✔️ Funcional |

#### 🛠️ Cambios aplicados


REVISION DEL APARTADO 4 DEL PROYECTO - PROCEDIMIENTOS ALMACENADOS Y FUNCIONES
1. **`usp_AsignarTurno`**: Se añadieron `BEGIN TRANSACTION` y `COMMIT TRANSACTION` explícitos dentro del bloque `TRY/CATCH`, para mantener consistencia con los otros dos procedimientos y garantizar que el `ROLLBACK` del `CATCH` tenga una transacción activa que deshacer en caso de error.

2. **Limpieza de datos residuales**: Se eliminaron registros de prueba dejados por ejecuciones anteriores (`TurnoTrabajo`, `Recarga`, `TransaccionPasaje`) y se restauraron los saldos originales de la tabla `Tarjeta`.

#### 🧪 Casos de prueba ejecutados

- **SP 1 – Recargar Tarjeta**
  - ✔️ Recarga exitosa (monto válido, tarjeta activa).
  - ✔️ Rechazo de monto negativo → *`El monto de la recarga debe ser mayor que cero.`*
  - ✔️ Rechazo de tarjeta bloqueada → *`La tarjeta no está activa; no admite recargas.`*

- **SP 2 – Validar Pasaje**
  - ✔️ Pasaje directo exitoso ($7.50).
  - ✔️ Pasaje con transbordo según regla vigente.
  - ✔️ Rechazo de tarjeta inexistente → *`La tarjeta indicada no existe.`*
  - ✔️ Rechazo de tarjeta en estado `Baja` → *`La tarjeta no está activa; no permite el paso.`*

- **SP 3 – Asignar Turno**
  - ✔️ Asignación exitosa (chofer activo + licencia vigente + unidad disponible).
  - ✔️ Rechazo de chofer inexistente → *`El chofer indicado no existe.`*
  - ✔️ Rechazo de unidad en mantenimiento → *`La unidad no está disponible para asignación.`*
  - ✔️ Rechazo de turno duplicado por restricción `UQ_Turno_chofer_fecha_tipo`.

- **Funciones escalares**
  - ✔️ `fn_CalcularSaldoTarjeta(1)` → retorna saldo consistente con historial de recargas/pasajes.
  - ✔️ `fn_DiasVencimientoLicencia(1)` → retorna días restantes hasta `2028-03-15`.
  - ✔️ `fn_TotalPasajerosLinea(1, '2026-01-01', '2026-12-31')` → retorna total de pasajeros.

#### 📌 Nota técnica importante

Durante las pruebas se detectó que **envolver los SPs en un `BEGIN TRANSACTION` externo con `ROLLBACK` final no funciona como se esperaba**, debido a que cada SP realiza su propio `COMMIT` interno. Esto provoca el error:

> `Msg 3998 – Uncommittable transaction is detected at the end of the batch.`

**Conclusión:** Para pruebas sin efectos permanentes, se recomienda usar `DELETE` selectivo sobre registros de prueba (filtrando por `referencia LIKE 'PRUEBA%'`) en lugar de `ROLLBACK` externo. Esta práctica quedó documentada para futuras iteraciones del proyecto.

---
