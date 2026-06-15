---
name: clima-local
description: Obtiene el clima actual de cualquier ciudad usando wttr.in (sin API key). Úsala cuando el usuario pida "el clima", "la temperatura", "cómo está el tiempo" de un lugar. Por defecto San José, Costa Rica.
---

# Clima local

Consulta el clima actual vía `wttr.in` con `curl`. No requiere API key ni dependencias.

## Uso

Ciudad por defecto: **San José** (Costa Rica). Si el usuario nombra otra ciudad, reemplaza `San José` por esa.

### Resumen rápido (una línea)

```bash
curl -s "https://wttr.in/San+José?format=%l:+%t+(sensaci%C3%B3n+%f)+%C+humedad+%h+viento+%w"
```

Formato:
- `%l` ubicación · `%t` temperatura · `%f` sensación térmica · `%C` condición
- `%h` humedad · `%w` viento · `%p` precipitación

### Detalle completo (en español, métrico)

```bash
curl -s "https://es.wttr.in/San+José?m&lang=es"
```

### Solo temperatura

```bash
curl -s "https://wttr.in/San+José?format=%t"
```

## Notas

- Forzar unidades métricas: añade `?m` (km/h, °C).
- Idioma español: usa el host `es.wttr.in` o el parámetro `lang=es`.
- Si `wttr.in` falla o no responde, informa al usuario y reintenta una vez; no uses datos cacheados de turnos previos.
- Reporta siempre la temperatura en °C y menciona condición, humedad y viento si están disponibles.
