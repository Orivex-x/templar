# Caching Guide

Templar includes a high-performance caching layer supporting memory, filesystem, and Redis cache providers.

---

## 1. Supported Cache Backends

- **`MemoryCache`:** In-memory dictionary cache. Ideal for local development and single-process instances.
- **`FileCache`:** Disk-persisted cache. Useful for persisting cached items between server restarts without external services.
- **`RedisCache`:** High-performance distributed cache for production multi-worker environments (requires `pip install "templar[cache]"`).
- **`NullCache`:** Selected automatically when caching is disabled.

---

## 2. Configuration

Configure your cache backend in `templar.config.yml`:

```yaml
dev:
  cache_enabled: true
  cache_backend: memory

prod:
  cache_backend: redis
  cache_redis_url: ${REDIS_URL}  # e.g., redis://localhost:6379/0
  cache_namespace: myapp_prod
```

Disable caching with `cache_enabled: false`. Cache TTL is set per value with
the `ttl` argument; there is no global `cache_ttl` setting.

---

## 3. Cache API Usage

`TemplarServer` exposes the configured cache facade as `server.cache`. For
standalone scripts, construct the provider from the active config and wrap it
in a `Cache` facade:

```python
from templar.cache import Cache, CacheManager
from templar.Config import Config

config = Config()
provider = CacheManager(config.get_active_config()).provider
cache = Cache(provider, namespace="myapp")

# Store a value (with optional TTL in seconds)
cache.set("weather_data_london", {"temp": 18, "condition": "Sunny"}, ttl=600)

# Retrieve a value
weather = cache.get("weather_data_london")
if weather:
    print(f"Temperature: {weather['temp']}°C")

# Delete a key
cache.delete("weather_data_london")

# Clear entire cache / namespace
cache.clear()
```

---

## 4. Cache Namespacing

The server cache facade namespaces keys. It hashes the configured
`cache_namespace`, or the project root by default, and uses that digest as the
key prefix. For a manually constructed facade, the namespace you pass is used
as the prefix:

```python
# Manually constructed facade:
# Cache(provider, namespace="myproject_v1")
# Stored key: "myproject_v1:weather_data_london"
```

Calling `cache.clear()` will only purge keys matching the configured namespace prefix.
