# API CRUD Flask

Autenticación: Incluir `X-API-KEY: TU_LLAVE` en cada request (excepto /health y /metrics)

## Endpoints:

### Sin autenticación:
- `GET /health` - Estado del servicio
- `GET /metrics` - Métricas de productos

### Con autenticación:
- `GET /products` - Listar todos los productos
- `POST /products` - Crear producto
- `GET /products/{id}` - Obtener producto específico
- `PUT /products/{id}` - Actualizar producto (parcial o completo)
- `DELETE /products/{id}` - Eliminar producto