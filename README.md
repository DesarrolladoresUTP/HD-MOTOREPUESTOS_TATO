<div align="center">

<img src="docs/banner.svg" alt="Motorepuestos Tato — sistema de gestión comercial" width="100%">

# Sistema de Gestión Motorepuestos Tato

**Plataforma web para gestionar ventas, compras, inventario y operaciones de almacén.**

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.5-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Base%20de%20datos-4479A1?logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Compilaci%C3%B3n-C71A36?logo=apachemaven&logoColor=white)

[Descripción](#descripción) · [Módulos](#módulos) · [Flujo operativo](#flujo-operativo) · [Tecnologías](#tecnologías) · [Instalación](#instalación) · [Estructura](#estructura)

</div>

---

## Descripción

El Sistema de Gestión Motorepuestos Tato centraliza las operaciones comerciales de una tienda de repuestos automotrices. Reúne la gestión de productos, existencias por sucursal, compras y ventas con herramientas para el personal de almacén y la atención de pedidos web.

La aplicación ofrece una interfaz web para el personal y una API REST que también sirve de base para la aplicación móvil de almacén.

## Módulos

| Módulo | Funcionalidad |
| --- | --- |
| Productos y categorías | Organiza el catálogo de repuestos y sus categorías. |
| Inventario | Consulta existencias por sucursal y registra ajustes de stock. |
| Almacén | Gestiona ubicaciones de productos y pedidos para su preparación. |
| Compras | Registra compras y el detalle de los productos adquiridos. |
| Ventas y caja | Gestiona ventas y operaciones de caja. |
| Cotizaciones | Registra cotizaciones y sus productos. |
| Tienda web | Presenta el catálogo para clientes y permite gestionar pedidos web. |
| Traslados | Gestiona movimientos de productos entre sucursales. |
| Reportes e historial | Consulta información de ventas y el historial de operaciones. |
| Administración | Gestiona sucursales, usuarios, roles y perfiles. |

## Flujo operativo

```mermaid
flowchart LR
    A["Catálogo de productos"] --> B["Consulta de stock"]
    B --> C["Venta o pedido web"]
    C --> D["Preparación en almacén"]
    D --> E["Entrega"]
    E --> F["Seguimiento y reportes"]
```

## Tecnologías

- **Java 17 y Spring Boot** — lógica de negocio y API REST.
- **Spring MVC y Thymeleaf** — procesamiento de solicitudes y vistas web.
- **Spring Data JPA y MySQL** — persistencia de datos.
- **HTML, CSS y JavaScript** — interfaz web.
- **Cloudinary** — integración para imágenes.
- **Maven** — gestión de dependencias y compilación.

## Instalación

### Requisitos

- JDK 17.
- MySQL disponible para la aplicación.
- Maven Wrapper incluido en el repositorio.

### Ejecución local

1. Clona el repositorio.

   ```bash
   git clone https://github.com/DesarrolladoresUTP/HD-MOTOREPUESTOS_TATO.git
   cd HD-MOTOREPUESTOS_TATO
   ```

2. Prepara la base de datos y configura las variables de tu entorno tomando como referencia `.env.example`. Completa la configuración de los servicios externos que utilizarás.
3. Inicia la aplicación.

   **Windows**

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

   **Linux o macOS**

   ```bash
   ./mvnw spring-boot:run
   ```

4. Abre en el navegador la dirección local indicada por Spring Boot.

Para ejecutar las pruebas disponibles, utiliza `./mvnw test` o `.\mvnw.cmd test` en Windows.

## Estructura

```text
src/main/
├── java/com/tato/motorepuestos/
│   ├── controller/   # Rutas web y API REST
│   ├── dto/          # Objetos de transferencia
│   ├── model/        # Entidades del negocio
│   ├── repository/   # Acceso a datos
│   └── service/      # Lógica de negocio
└── resources/
    └── static/       # Páginas y recursos web
```

## Aplicación móvil de almacén

El sistema se complementa con [Tato Almacén para Android](https://github.com/JuanLpzA/APP-ALMACEN-TATO), orientada al personal que recibe avisos, localiza productos y confirma entregas.

---

<div align="center">

**Motorepuestos Tato**

Gestión comercial y operaciones de almacén

</div>
