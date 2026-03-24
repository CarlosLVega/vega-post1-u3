# Patrones Estructurales – Taller Unidad 3

## Descripción

Este proyecto implementa los patrones de diseño estructurales **Adapter** y **Composite** en un entorno basado en **Spring Boot**, con el objetivo de modelar un sistema de tienda que gestiona pagos y un catálogo jerárquico de productos.

La solución integra múltiples tecnologías de pago mediante adaptación de interfaces incompatibles y representa un catálogo de productos mediante una estructura compuesta, permitiendo operaciones uniformes sobre elementos individuales y agrupaciones.

---

## Objetivos

* Aplicar el patrón Adapter para integrar APIs externas de pago.
* Implementar el patrón Composite para representar un catálogo jerárquico.
* Utilizar inyección de dependencias en Spring Boot.
* Validar el comportamiento mediante pruebas unitarias.
* Construir una solución desacoplada, extensible y mantenible.

---

## Patrones Implementados

### Adapter

El patrón Adapter se utiliza para integrar dos sistemas de pago con interfaces incompatibles:

* **PayPalAPI**
* **StripeAPI**

Ambos son adaptados a la interfaz común:

```
PasarelaPago
```

Esto permite que el sistema utilice cualquier pasarela de pago sin modificar el código cliente, cumpliendo el principio de inversión de dependencias y el principio Open/Closed.

---

### Composite

El patrón Composite se emplea para modelar el catálogo de productos:

* **Producto**: elemento hoja con precio individual.
* **Categoria**: contenedor que puede agrupar múltiples elementos (productos o subcategorías).

Ambos implementan la interfaz común:

```
ItemCatalogo
```

Esto permite tratar objetos individuales y compuestos de manera uniforme, facilitando operaciones como cálculo de precio total y visualización jerárquica.

---

## Estructura del Proyecto

```
src/main/java/com/universidad/tienda
 ├── TiendaApp.java
 ├── adapter
 │   ├── PasarelaPago.java
 │   ├── PayPalAPI.java
 │   ├── StripeAPI.java
 │   ├── PayPalAdapter.java
 │   └── StripeAdapter.java
 │
 ├── composite
 │   ├── ItemCatalogo.java
 │   ├── Producto.java
 │   └── Categoria.java
 │
 └── servicio
     └── TiendaServicio.java
```

---

## Tecnologías Utilizadas

* Java 17
* Spring Boot 3.x
* Maven
* JUnit 5

---

## Ejecución del Proyecto

Ubicado en la raíz del proyecto:

### Compilación

```
mvn clean compile
```

### Ejecución

```
mvn spring-boot:run
```

---

## Pruebas Unitarias

Para ejecutar las pruebas:

```
mvn test
```

Las pruebas validan:

* Funcionamiento de los adaptadores (PayPal y Stripe)
* Manejo de errores en tokens inválidos
* Cálculo correcto del precio total en estructuras Composite
* Composición jerárquica de categorías

---

## Ejemplo de Ejecución

El sistema genera una salida que incluye:

* Representación jerárquica del catálogo
* Cálculo de precios totales
* Procesamiento de pago mediante una pasarela seleccionada

---

## Principios de Diseño Aplicados

* **Single Responsibility Principle (SRP)**
* **Open/Closed Principle (OCP)**
* **Dependency Inversion Principle (DIP)**
* Bajo acoplamiento entre módulos
* Alta cohesión en componentes

---

## Conclusión

El proyecto demuestra la aplicación efectiva de patrones estructurales en un contexto realista, integrando sistemas externos y modelando estructuras complejas de datos. La solución es extensible, mantenible y cumple con buenas prácticas de ingeniería de software, apoyándose en el ecosistema Spring para la gestión de dependencias y ejecución.