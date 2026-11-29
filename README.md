# BarrioTickera

## 1. Setup

### 1.1 Requerimientos

- Docker
- Docker Compose
- python >=3.14

### 1.2 Base de datos

Levantar contendor con compose:

```bash
docker compose up
```

Cada vez que tenga que crearse/recrearse el volumen se van a aplicar
automáticamente los scripts de configuración, ddl y poblado de tablas.

Para bajar la BD:

```bash
docker compose down
```

#### Eliminar DB

Para bajar el contenedor **y eliminar** los volumenes/db usar `-v`:

```bash
docker compose down -v
```

### 1.3 Python

Instalar entorno virtual, uv y dependencias:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install uv
uv sync
```

## 2. Ejecutar

Simplemente ejecutar:

```bash
uv run main.py
```

> [!IMPORTANT]
>
> No olvidar cargar el entorno virtual antes de ejecutar:
>
> ```bash
> source .venv/bin/activate
> ```

---

## Probar las 3 etapas de la venta de una entrada

### 1. Reserva

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
ALTER SESSION SET CURRENT_SCHEMA = TICKETERA_APP;
SET SERVEROUTPUT ON;

DECLARE
    v_entradas pkg_venta.t_lista_ids;
    v_reservas pkg_venta.t_lista_ids;
BEGIN
    v_entradas(1) := 101;

    pkg_venta.reservar_entradas(
        p_ids_entradas => v_entradas,
        p_id_evento    => 1,
        p_ids_reservas => v_reservas
    );

    DBMS_OUTPUT.PUT_LINE('ID Reserva generado: ' || v_reservas(1));
    COMMIT;
END;
/
```

### 2. Venta

```sql
DECLARE
    v_entradas pkg_venta.t_lista_ids;
BEGIN
    v_entradas(1) := 101;

    pkg_venta.generar_servicios_entradas(
        p_ids_entradas => v_entradas,
        p_id_evento    => 1
    );

    COMMIT;
END;
/
```

### 3. Generar servicios

```sql
DECLARE
    v_entradas pkg_venta.t_lista_ids;
BEGIN
    v_entradas(1) := 101;

    pkg_venta.generar_servicios_entradas(
        p_ids_entradas => v_entradas,
        p_id_evento    => 1
    );

    COMMIT;
END;
/
```

### 4. Revisión de venta y generación de servicios

```sql
SELECT e.id_entrada,
       es.nombre AS estado,
       e.id_venta_entrada,
       (SELECT COUNT(*) FROM consumos_entradas ce WHERE ce.id_entrada = e.id_entrada) AS servicios_generados
  FROM entradas e
  JOIN estados_entradas es
    ON es.id_estado_entrada = e.id_estado_entrada
 WHERE e.id_entrada = 101;
```
