# Taller 5 En Clase- JPA Tutorial con Spring Boot

**Autor:** Sebastian Cardona Parra  
**GitHub Username:** SebastianCardona-P  
**Curso:** AREP - Noveno Semestre  
**Universidad:** Escuela Colombiana de Ingeniería Julio Garavito

## Descripción

Este proyecto es un tutorial práctico de **Java Persistence API (JPA)** desarrollado con **Spring Boot**. El taller demuestra los conceptos fundamentales de JPA para el mapeo objeto-relacional y la persistencia de datos en una base de datos relacional.

## ¿Qué hace la aplicación?

La aplicación implementa un sistema básico de gestión de clientes utilizando JPA y Spring Data. Sus principales funcionalidades incluyen:

### Entidades y Persistencia

- **Customer Entity**: Modelo que representa un cliente con atributos `id`, `firstName` y `lastName`
- **Generación automática de ID**: Utiliza `@GeneratedValue` con estrategia `AUTO`
- **Mapeo JPA**: Configuración completa de anotaciones JPA para persistencia

### Operaciones CRUD

La aplicación demuestra las operaciones básicas de base de datos:

1. **Create (Crear)**: Inserción de nuevos clientes
2. **Read (Leer)**:
   - Búsqueda por ID específico
   - Búsqueda por apellido
   - Listado de todos los clientes
3. **Update y Delete**: Implementados a través del repositorio CrudRepository

### Repositorio de Datos

- **CustomerRepository**: Interface que extiende `CrudRepository`
- **Métodos personalizados**: `findByLastName()` para búsquedas específicas
- **Consultas automáticas**: Spring Data genera automáticamente las consultas SQL

### Demostración en Consola

Al ejecutar la aplicación, se realizan automáticamente las siguientes operaciones:

```java
// Inserción de clientes de ejemplo
repository.save(new Customer("Jack", "Bauer"));
repository.save(new Customer("Chloe", "O'Brian"));
repository.save(new Customer("Kim", "Bauer"));
repository.save(new Customer("David", "Palmer"));
repository.save(new Customer("Michelle", "Dessler"));

// Búsqueda y visualización de resultados
repository.findAll();           // Todos los clientes
repository.findById(1L);        // Cliente específico
repository.findByLastName("Bauer"); // Clientes por apellido
```

## Tecnologías Utilizadas

- **Java 21**
- **Spring Boot 3.5.5**
- **Spring Data JPA**
- **Base de datos H2** (en memoria)
- **Maven** para gestión de dependencias
- **SLF4J** para logging

## Estructura del Proyecto

```
src/
├── main/
│   ├── java/
│   │   └── edu/escuelaing/tallerJPA/
│   │       ├── TallerJpaApplication.java    # Clase principal con demo
│   │       ├── entity/
│   │       │   └── Customer.java            # Entidad JPA
│   │       └── repository/
│   │           └── CustomerRepository.java  # Repositorio de datos
│   └── resources/
│       ├── application.properties           # Configuración de la aplicación
│       ├── static/                         # Recursos estáticos
│       └── templates/                      # Plantillas (si se usan)
└── test/
    └── java/
        └── edu/escuelaing/tallerJPA/
            └── TallerJpaApplicationTests.java # Pruebas unitarias
```

## Prerequisitos

- **Java 21** o superior
- **Maven 3.6+**
- **Git** (para clonar el repositorio)

## Instalación y Ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/SebastianCardona-P/AREP-TALLER5-ENCLASE.git
cd AREP-TALLER5-ENCLASE
```

### 2. Compilar el proyecto

```bash
mvn clean compile
```

### 3. Ejecutar la aplicación

```bash
mvn spring-boot:run
```

### 4. Verificar la ejecución

La aplicación se ejecutará y mostrará en la consola:

- Lista de todos los clientes guardados
- Búsqueda de cliente por ID
- Búsqueda de clientes por apellido "Bauer"

### Alternativa con JAR ejecutable

```bash
# Empaquetar la aplicación
mvn clean package

# Ejecutar el JAR generado
java -jar target/tallerJPA-0.0.1-SNAPSHOT.jar
```

## Salida Esperada

Al ejecutar la aplicación, verás una salida similar a:

```
Customers found with findAll():
-------------------------------
Customer[id=1, firstName='Jack', lastName='Bauer']
Customer[id=2, firstName='Chloe', lastName='O'Brian']
Customer[id=3, firstName='Kim', lastName='Bauer']
Customer[id=4, firstName='David', lastName='Palmer']
Customer[id=5, firstName='Michelle', lastName='Dessler']

Customer found with findById(1L):
--------------------------------
Customer[id=1, firstName='Jack', lastName='Bauer']

Customer found with findByLastName('Bauer'):
--------------------------------------------
Customer[id=1, firstName='Jack', lastName='Bauer']
Customer[id=3, firstName='Kim', lastName='Bauer']
```

## Base de Datos

La aplicación utiliza **H2 Database** configurada en memoria, lo que significa:

- No requiere instalación adicional de base de datos
- Los datos se crean al iniciar la aplicación
- Los datos se eliminan al cerrar la aplicación
- Ideal para pruebas y demostraciones

## Resolución de Problemas Comunes

### Error de Puerto 8080 en Uso

Si encuentras el error `Port 8080 was already in use`, puedes:

1. **Cambiar el puerto en `application.properties`:**

```properties
server.port=8081
```

### Errores de Compilación

Verifica que tienes:

- Java 21 instalado correctamente
- Maven configurado en el PATH
- Variables de entorno JAVA_HOME configuradas

## Archivo de Ejemplo - AWS CLI

En este repositorio se incluye el archivo `Salidas de cli.txt` que contiene **ejemplos de salidas de comandos de Amazon Web Services CLI** cuando se crea una instancia EC2 desde la línea de comandos. Este archivo demuestra:

- Creación de Key Pairs para acceso SSH
- Configuración de Security Groups
- Lanzamiento de instancias EC2
- Configuración de reglas de firewall

Este archivo complementa el aprendizaje mostrando cómo interactuar con servicios cloud mediante CLI, una habilidad importante en el desarrollo moderno.

## Conceptos JPA Demostrados

### Anotaciones Principales

- `@Entity`: Marca la clase como entidad JPA
- `@Id`: Define la clave primaria
- `@GeneratedValue`: Configuración de generación automática de IDs

### Estrategias de Persistencia

- **Repositorio**: Patrón Repository para abstracción de datos
- **Herencia de CrudRepository**: Operaciones CRUD automáticas
- **Consultas derivadas**: Métodos que generan consultas automáticamente

### Gestión de Transacciones

- Spring Boot maneja automáticamente las transacciones
- Cada operación del repositorio se ejecuta en su propia transacción

## Aprendizajes Clave

1. **Configuración mínima**: Spring Boot Auto-configuration simplifica la configuración de JPA
2. **Convención sobre configuración**: Nombres de métodos generan consultas automáticamente
3. **Inyección de dependencias**: El repositorio se inyecta automáticamente en el CommandLineRunner
4. **Logging**: SLF4J proporciona un sistema de logging robusto y configurable

## Próximos Pasos

Para extender este tutorial, considera:

- Agregar endpoints REST para operaciones CRUD
- Implementar una interfaz web con Thymeleaf
- Configurar una base de datos persistente (MySQL, PostgreSQL)
- Añadir validaciones con Bean Validation
- Implementar pruebas unitarias e integración

## Referencias

- [Spring Data JPA Reference Documentation](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
- [Spring Boot Documentation](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- [JPA Specification](https://jakarta.ee/specifications/persistence/)

---

**Nota**: Este proyecto fue desarrollado como parte del Taller 5 en clase de la materia AREP en la Escuela Colombiana de Ingeniería Julio Garavito.
