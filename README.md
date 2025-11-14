# SpringDataJpaSetupBooks

¡Proyecto final del curso de Spring Boot! Una aplicación simple para gestionar una biblioteca de libros usando Spring Data JPA. Implementa operaciones CRUD (Crear, Leer, Actualizar, Eliminar) para entidades como `Book` y `Author`, con persistencia en base de datos.

## Descripción
Este proyecto demuestra el setup básico de Spring Boot con JPA para manejar datos relacionales. Incluye:
- Entidades JPA anotadas (@Entity, @Id, @ManyToOne).
- Repositorios extendiendo `JpaRepository` para queries automáticas.
- Configuración de base de datos embebida (H2) para pruebas rápidas.
- Tests unitarios para validar la lógica.

Ideal para aprender persistencia en apps backend. Lo creé al finalizar el curso, aplicando conceptos como auto-configuración de Spring y manejo de transacciones.

## Tecnologías Utilizadas
- **Lenguaje**: Java 25
- **Framework**: Spring Boot
- **Persistencia**: Spring Data JPA + Hibernate
- **Base de Datos**: H2 para testing y PostgreSQL
- **Build Tool**: Maven
- **Testing**: JUnit 5 + Spring Boot Test
- **Otras**: Lombok (para código limpio), Spring Web (para APIs REST opcionales), PostMan,Docker

## Requisitos
- Java 25+ instalado.
- Maven 3.6+.
- Docker
- IDE IntelliJ o Eclipse (recomendado).
