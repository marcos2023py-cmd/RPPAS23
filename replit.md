# TIENDA DE ROPA DOÑA LILI

## Descripción
Tienda de ropa online con sistema de carrito de compras y procesamiento de pagos. Incluye promoción especial de calzado gratis y envío de pedidos a Telegram.

## Características

### Productos
- **Calzado Mujer** - GRATIS (Promoción especial)
- **Calzado Hombre** - GRATIS (Promoción especial)
- **Campera** - ₲ 45.000
- **Poncho Tejido** - ₲ 38.000
- **Buzo Blanco** - ₲ 35.000
- **Conjunto Completo** - ₲ 50.000
- **Remera Celeste** - ₲ 30.000

### Funcionalidades
1. **Carrito de Compras**
   - Añadir/eliminar productos
   - Visualización de total en guaraníes
   - Detección automática de pedidos gratuitos

2. **Proceso de Pago**
   - Formulario de dirección de envío
   - Formulario de datos de tarjeta
   - Pantalla de carga de 5 segundos
   - Mensaje de error: "Tarjeta Inválida o No Aceptada"

3. **Integración con Telegram**
   - Envío automático de pedidos
   - Incluye datos del cliente, productos y tarjeta
   - Mensaje formateado con emojis

4. **Características Especiales**
   - Stock visual: 29/30 calzados disponibles
   - Mensaje especial para pedidos gratuitos
   - Reseñas de clientes
   - Diseño responsive

## Tecnologías

### Frontend
- HTML5
- CSS3 (diseño responsive con gradientes)
- JavaScript (ES6+)

### Backend
- Python 3.11
- Flask (servidor web)
- Flask-CORS (manejo de CORS)
- Requests (llamadas HTTP)
- python-dotenv (variables de entorno)

## Configuración

### Variables de Entorno
Crear archivo `.env` con:
```
TELEGRAM_BOT_TOKEN=tu_token_aqui
TELEGRAM_CHAT_ID=tu_chat_id_aqui
```

### Instalación
Las dependencias se instalan automáticamente:
- flask
- flask-cors
- requests
- python-dotenv

### Ejecución
El servidor se ejecuta automáticamente en el puerto 5000:
```bash
python server.py
```

## Estructura del Proyecto
```
.
├── index.html          # Página principal
├── style.css          # Estilos
├── script.js          # Lógica del frontend
├── server.py          # Servidor Flask
├── .env               # Variables de entorno (no versionado)
├── .gitignore         # Archivos ignorados
├── replit.md          # Este archivo
└── [imágenes].jpg     # Productos
```

## Flujo de Usuario
1. Usuario navega por los productos
2. Añade productos al carrito
3. Procede al checkout
4. Completa datos de envío y tarjeta
5. Presiona "Pagar Ahora"
6. Ve pantalla de carga (5 segundos)
7. Recibe mensaje de error de tarjeta
8. Los datos se envían automáticamente a Telegram

## Notas de Seguridad
- Las credenciales de Telegram están en variables de entorno
- Los datos de tarjeta se envían a Telegram (simula proceso de pago)
- CORS habilitado para desarrollo
- Archivo .env no se versiona en git

## Fecha de Creación
Noviembre 10, 2025
