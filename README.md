# EasyShop

Plataforma de comercio electrónico personalizable, desarrollada en equipo para emprendimientos en la asignatura Consultoría Informática, mediante la metodología Aprendizaje + Servicio (A+S).

Cada tienda permite administrar su identidad, catálogo, pedidos y configuración desde un panel. El comprador puede explorar productos, comprar y consultar sus pedidos. Las funciones opcionales incluyen cotizaciones, reseñas, blog y suscripciones.

## Tiendas en producción

- [Alan Zárate](https://alanzarate.com/)
- [Taller Maché](https://mache.cl/)

## Equipo

- Cristóbal Quezada
- Emilio San Martín
- Giuliana Zúñiga
- Eidan Huiscan
- Luciano Araya
- Jhonatan de la Cruz
- Javier Vallejos

Esta es una copia pública del proyecto de equipo para portafolio. Conserva el código y los créditos, con un historial nuevo y sin los documentos de despliegue específicos de los servidores de los clientes.

## Tecnologías

- Frontend: React, Vite, JavaScript y CSS.
- Backend: Python, Django y Django REST Framework.
- Datos: PostgreSQL mediante el ORM de Django y MongoDB mediante MongoEngine.
- Integraciones: autenticación con Google, Transbank, Mercado Pago, Chilexpress y correo mediante Resend o SMTP, según la configuración de la tienda.
- Pruebas: unittest y Django/DRF, Vitest con Testing Library y Playwright.
- Ejecución y despliegue: Docker Compose, Gunicorn y Caddy.

Las versiones de Python y de las imágenes de servicios se indican en los Dockerfile y archivos Compose; las dependencias están en [requirements.txt](requirements.txt), [frontend/package.json](frontend/package.json) y [frontend/package-lock.json](frontend/package-lock.json).

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `frontend/` | Aplicación React y pruebas de interfaz y navegador. |
| `backend_project/` | Configuración y rutas principales de Django. |
| `ecommerce/domain/` | Reglas y contratos del negocio. |
| `ecommerce/application/` | Casos de uso y contratos de aplicación. |
| `ecommerce/infrastructure/` | API, modelos, repositorios y adaptadores de servicios externos. |
| `deploy/` | Archivos de Docker y Caddy y plantilla genérica para configurar una tienda. |
| `docs/` | Manuales de usuario, contratos de API y documentación de pruebas. |
| `tools/qa/` | Herramientas para verificaciones reproducibles. |

## Manuales de usuario

- Administrador: [guía](docs/manual-uso-panel/README.md), [PDF](docs/manual-uso-panel/Manual_de_uso_del_panel_Ecode.pdf) y [Word](docs/manual-uso-panel/Manual_de_uso_del_panel_Ecode.docx).
- Comprador: [guía](docs/manual-uso-comprador/README.md), [PDF](docs/manual-uso-comprador/Manual_de_uso_del_comprador_Ecode.pdf) y [Word](docs/manual-uso-comprador/Manual_de_uso_del_comprador_Ecode.docx).

Las capturas de los manuales corresponden a una tienda ficticia. Los nombres, correos, pedidos y datos bancarios de ejemplo no deben utilizarse para realizar pagos o contactar a personas.

## Configuración

La copia no contiene bases de datos, imágenes cargadas por clientes ni credenciales reales. Para ejecutarla se deben instalar las dependencias, levantar PostgreSQL y MongoDB, preparar las variables de entorno y ejecutar las migraciones de Django.

- Desarrollo: [.env.example](.env.example), [frontend/.env.example](frontend/.env.example) y [docker-compose.yml](docker-compose.yml).
- Despliegue: [deploy/tienda.env.example](deploy/tienda.env.example) y [deploy/docker-compose.yml](deploy/docker-compose.yml).

Los valores de desarrollo son ejemplos locales. Los archivos `.env`, las credenciales y los documentos particulares de los servidores quedan fuera de esta publicación. Los medios de pago y couriers se configuran desde el panel con las credenciales de cada tienda.

## Documentación técnica y pruebas

- [Contratos del catálogo](docs/CONTRATOS_CATALOGO.md).
- [Imágenes del catálogo](docs/IMAGENES_CATALOGO.md).
- [Contrato OpenAPI de autenticación](docs/openapi.json).
- [Seguridad y contratos de acceso](docs/security-qa.md).
- [Procedimientos de suscripciones](docs/manual-uso-panel/suscripciones.md).
- [Accesibilidad](docs/scrum-148-qa.md) y [rendimiento](docs/scrum-149-qa.md).

Las evidencias y guías QA documentan las verificaciones realizadas durante el desarrollo del equipo; no representan una ejecución nueva de todas las pruebas de esta copia.
