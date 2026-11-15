# Comandos Docker para Redis

```bash
docker compose up -d redis           # levantar solo el servicio Redis
docker compose logs -f redis         # ver logs en vivo
docker exec -it ecommerce-redis redis-cli -a ${REDIS_PASSWORD}   # conectarte a la CLI de Redis
```

## Comandos Redis (dentro de redis-cli)

### Básicos de strings (lo que más vas a usar para la blacklist de JTI)

```redis
SET clave valor              # guardar un valor
SET clave valor EX 900       # guardar con expiración en segundos (900 = 15 min)
GET clave                    # leer un valor
EXISTS clave                 # 1 si existe, 0 si no — el chequeo clave para la blacklist
DEL clave                    # eliminar manualmente
TTL clave                    # segundos restantes antes de que expire (-1 = sin expiración, -2 = no existe)
```

### Exploración / debugging

```redis
KEYS *                       # listar TODAS las claves (solo para debug local, nunca en producción con datos grandes)
SCAN 0                       # forma segura de iterar claves en producción (no bloquea Redis)
DBSIZE                       # cuántas claves hay en total
FLUSHDB                      # borrar TODO en la base de datos actual (cuidado, irreversible)
FLUSHALL                     # borrar todo en TODAS las bases de datos de Redis
```

### Info del servidor

```redis
PING                         # debería responder PONG — confirma que Redis está vivo
INFO                         # estadísticas completas del servidor
CONFIG GET maxmemory         # ver configuración específica
```

### Salir de la CLI

```redis
EXIT
```
