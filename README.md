<div align="center">

<img src="docs/altoque-banner.svg" alt="Altoque — reportes ciudadanos y gestión municipal en Chiclayo" width="100%">

# Altoque

**Plataforma de reportes ciudadanos para la gestión de incidencias municipales en Chiclayo.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.6-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Base%20de%20datos-4479A1?logo=mysql&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-Interfaz%20web-005F0F?logo=thymeleaf&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Compilaci%C3%B3n-C71A36?logo=apachemaven&logoColor=white)

[Descripción](#descripción) · [Funciones](#funciones) · [Flujo ciudadano](#flujo-ciudadano) · [Tecnologías](#tecnologías) · [Instalación](#instalación) · [Estructura](#estructura)

</div>

---

## Descripción

Altoque es una plataforma web de innovación cívica que conecta el reporte de incidencias ciudadanas con su seguimiento municipal. Está orientada al contexto de la Municipalidad de Chiclayo y reúne la ubicación, las evidencias y el estado de los reportes en una misma plataforma.

Los ciudadanos pueden registrar incidencias y consultar su seguimiento. El personal municipal dispone de un panel para revisar reportes, gestionar su atención y visualizar información agregada.

## Funciones

| Área | Capacidades |
| --- | --- |
| Reportes ciudadanos | Registro de incidencias con categoría, descripción, ubicación y fotografía. |
| Agrupación | Consolidación de reportes cercanos relacionados según los criterios configurados. |
| Mapa | Visualización geográfica de reportes y consulta de incidencias cercanas. |
| Seguimiento | Consulta de estados, avances y notificaciones para el ciudadano. |
| Asistencia con IA | Análisis de fotografías como apoyo al registro de incidencias. |
| Panel municipal | Gestión y moderación de reportes, evidencias y usuarios. |
| Estadísticas | Consulta de indicadores y distribución de reportes. |
| Configuración | Ajustes de parámetros operativos del sistema desde el panel. |

## Flujo ciudadano

```mermaid
flowchart LR
    A["Ciudadano registra incidencia"] --> B["Ubicación y evidencia"]
    B --> C["Registro y agrupación de reportes"]
    C --> D["Revisión municipal"]
    D --> E["Actualización de estado y avances"]
    E --> F["Seguimiento ciudadano"]
```

## Tecnologías

- **Java 21 y Spring Boot** — aplicación web y API REST.
- **Spring MVC y Thymeleaf** — vistas web y procesamiento de solicitudes.
- **Spring Data JPA y MySQL** — persistencia de datos.
- **HTML, CSS y JavaScript** — interfaz del navegador.
- **Cloudinary** — gestión de imágenes.
- **Google Cloud Vertex AI** — asistencia para analizar fotografías.
- **Maven** — gestión de dependencias y compilación.

## Instalación

### Requisitos

- JDK 21.
- MySQL disponible para la aplicación.
- Acceso a los servicios externos utilizados por las funciones de imágenes y análisis de fotografías, si se habilitan.

### Ejecución local

1. Clona el repositorio.

   ```bash
   git clone https://github.com/JuanLpzA/altoque_innovacion.git
   cd altoque_innovacion
   ```

2. Prepara la base de datos MySQL y configura las variables de entorno de tu instalación tomando como referencia `.env.example`. Define las variables en el entorno de ejecución de tu IDE o terminal.
3. Inicia la aplicación con el wrapper de Maven.

   **Windows**

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

   **Linux o macOS**

   ```bash
   ./mvnw spring-boot:run
   ```

4. Abre la dirección local y el puerto indicados en la salida de Spring Boot.

Para ejecutar las pruebas disponibles, utiliza `./mvnw test` o `.\mvnw.cmd test` en Windows.

## Estructura

```text
src/
├── main/
│   ├── java/com/innovacion/altoque/
│   │   ├── controller/   # Controladores web y API
│   │   ├── dto/          # Solicitudes y respuestas
│   │   ├── model/        # Entidades del dominio
│   │   ├── repository/   # Persistencia
│   │   └── service/      # Lógica de negocio
│   └── resources/
│       ├── templates/    # Vistas ciudadanas y municipales
│       └── static/       # Recursos web
└── test/                 # Pruebas
```

---

<div align="center">

**Altoque**

Innovación cívica · Chiclayo, Perú

</div>
