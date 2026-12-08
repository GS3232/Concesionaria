# 🚗 Concesionaria de Autos y Motos

Aplicación desarrollada en **Java** que simula el funcionamiento de una concesionaria. Al ejecutarse:

- Carga un listado de autos y motos.
- Muestra sus datos por consola con formato de moneda local.
- Busca el vehículo más caro, el más barato y el que contiene la letra **Y** en su modelo.
- Ordena los vehículos por precio y por orden natural (marca, modelo y precio).

## 🧠 Conceptos y herramientas aplicadas

- **Abstracción y herencia:** clase abstracta `Vehiculo` como base común y subclases `Auto` y `Moto`.
- **Interfaz y polimorfismo:** interfaz `IGestionAutomotriz` y sobrescritura de `toString()` para recorrer e imprimir cualquier vehículo de forma genérica.
- **Orden natural:** implementación de `Comparable` en `Vehiculo` para ordenar por marca, modelo y precio.
- **Lombok:** uso de `@Getter` y `@AllArgsConstructor` para evitar código repetitivo.
- **Collections y Stream API:** manejo de listas (`List` y `ArrayList`) y uso de Streams para búsquedas y ordenamientos.

## 📁 Estructura del proyecto

| Paquete | Contenido |
|---|---|
| `entidades` | Clases `Vehiculo`, `Auto` y `Moto` |
| `interfaces` | Interfaz `IGestionAutomotriz` |
| `operaciones` | `ConcesionariaService`, con la lógica de carga, búsquedas, ordenamientos e impresión |
| `test` | `TestVehiculos`, para ejecutar y probar el funcionamiento |

## ▶️ Cómo ejecutar el proyecto

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/GS3232/Concesionaria.git
   ```
2. Abrir el proyecto en Visual Studio Code.
3. Ir a `TestVehiculos.java` (dentro de `test`) y ejecutar con **Run**.
4. Ver los resultados en la consola.

> **Requisitos:** JDK 21 o superior. El proyecto usa Maven (incluye `mvnw`, así que no hace falta instalarlo) y está creado con Spring Boot 3.5.7. Lombok ya viene configurado en el `pom.xml`.

> Si usás VS Code, instalá la extensión **Lombok Annotations Support** para evitar errores falsos en el editor.

## 📸 Ejemplo de salida

```
Marca: Peugeot // Modelo: 206 // Puertas: 4 // Precio: $200.000,00
Marca: Honda // Modelo: Titan // Cilindrada: 125c // Precio: $60.000,00
Marca: Peugeot // Modelo: 208 // Puertas: 5 // Precio: $250.000,00
Marca: Yamaha // Modelo: YBR // Cilindrada: 160c // Precio: $80.500,50

===================================

Vehículo más caro: Peugeot 208
Vehículo más barato: Honda Titan
Vehículo que contiene en el modelo la letra 'Y': Yamaha YBR $80.500,50

===================================

Vehículos ordenados por precio de mayor a menor:
Peugeot 208
Peugeot 206
Yamaha YBR
Honda Titan

===================================

Vehículos ordenados por orden natural (marca, modelo, precio):
Marca: Honda // Modelo: Titan // Cilindrada: 125c // Precio: $60.000,00
Marca: Peugeot // Modelo: 206 // Puertas: 4 // Precio: $200.000,00
Marca: Peugeot // Modelo: 208 // Puertas: 5 // Precio: $250.000,00
Marca: Yamaha // Modelo: YBR // Cilindrada: 160c // Precio: $80.500,50
```

## 👩‍💻 Autora

**Natalia Díaz** · [GitHub](https://github.com/GS3232)
