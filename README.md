# Líneas Unidas: sistema de gestión de viajes y boletos

Sistema web para la empresa de transporte **Líneas Unidas SERPEVASS-Miahuatecos**, que da servicio de pasajeros en la región de Oaxaca. Organiza viajes, horarios y boletos, y permite a los clientes reservar en línea.

> Proyecto en equipo desarrollado en el Instituto Tecnológico de Oaxaca. Repositorio original: [Gaby0-0/LineasUnidas](https://github.com/Gaby0-0/LineasUnidas).

## Qué hace

- **Clientes:** se registran, inician sesión, consultan viajes y horarios, reservan boletos y editan sus datos.
- **Empleados:** paneles para taquillero, checador y gerente, además de la gestión de empleados.
- **Modelo del negocio:** rutas, viajes, horarios, unidades (Urvans), conductores y boletos, con su lógica en servicios de Spring.
- Páginas públicas de inicio, nosotros y contacto.

Objetivos planteados para el proyecto: control de cancelaciones con política de 2 horas antes del viaje, validación de boletos sin duplicados y registro de conductores y unidades.

## Stack

- **Backend:** Java 21, Spring Boot 3.5 (Web, Data JPA, Security)
- **Frontend:** Thymeleaf, HTML, CSS y JavaScript
- **Base de datos:** MySQL (el esquema se crea con `src/main/resources/scripts/lineas_unidas.sql`)
- **Build:** Maven

## Mis aportaciones

- **Capa de datos y negocio:** repositorios y servicios de rutas, viajes, horarios, Urvans, conductores, checadores, taquilleros, gerentes, usuarios y boletos.
- **Reservas:** flujo para que el cliente reserve boletos (controlador, servicio, consultas y la vista del usuario), con ajustes al modelo de `Boleto`, `Viaje` y `HorarioViaje` y al script SQL.
- **Perfil del cliente:** edición de los datos del cliente desde su cuenta.
- **Interfaz de empleados:** vista para la gestión de empleados.

## Cómo correrlo

Requisitos: Java 21 y MySQL corriendo en `localhost:3306`.

1. Ajusta usuario y contraseña de MySQL en `src/main/resources/application.properties`. La base `lineas_unidas` se crea sola al arrancar.
2. Ejecuta:

```bash
./mvnw spring-boot:run
```

3. Abre `http://localhost:8080`.

## Equipo

Gabriela Martínez ([@Gaby0-0](https://github.com/Gaby0-0)), Magali Carranza ([@MagaliCarranza](https://github.com/MagaliCarranza)), Yamile Crisantos ([@Yamile-Crisantos](https://github.com/Yamile-Crisantos)) e Itzel Ortiz ([@ItzelOrtix](https://github.com/ItzelOrtix)).
