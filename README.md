# Proyecto-Parqueadero
Proyecto Parqueadero | Guia 1 | Desarrollo de Software
Este proyecto implementa un sistema de gestión de parqueadero orientado a objetos, diseñado para registrar la entrada y salida de vehículos, calcular el costo de estadía según el tipo de vehículo y simular el funcionamiento completo del sistema.
Objetivo
Desarrollar una aplicación modular y extensible que permita administrar vehículos en un parqueadero, aplicando principios de diseño como herencia, polimorfismo, encapsulamiento y agregación.
Estructura del Proyecto
El sistema está compuesto por las siguientes clases:
- Vehiculo: clase abstracta que define atributos comunes y el método abstracto calcularCosto.
- Automovil, Motocicleta, Camion: subclases que extienden Vehiculo y definen su propia lógica de cálculo de tarifa.
- Parqueadero: clase gestora que administra la lista de vehículos, registra entradas y salidas, y calcula el costo de estadía.
- Main: clase principal que simula el funcionamiento del sistema.
Funcionalidades
- Registro de entrada de vehículos con hora de ingreso.
- Cálculo automático del tiempo de estadía.
- Aplicación de tarifas diferenciadas por tipo de vehículo.
- Registro de salida y cálculo del costo total.
- Simulación de flujo completo desde la entrada hasta la salida.
Principios de Diseño Aplicados
- Herencia: para reutilizar atributos y métodos comunes entre tipos de vehículos.
- Polimorfismo: para calcular tarifas de forma dinámica según el tipo de vehículo.
- Encapsulamiento: todos los atributos son privados y se accede a ellos mediante getters y setters.
- Agregación: el parqueadero contiene una lista de vehículos sin controlar su ciclo de vida.
Requisitos Técnicos
- Java 8 o superior
- IDE recomendado: IntelliJ IDEA, Eclipse o NetBeans
Ejecución
- Clona el repositorio.
- Abre el proyecto en tu IDE.
- Ejecuta la clase Main para simular el funcionamiento del sistema.
Ejemplo de Uso
Vehiculo moto = new Motocicleta("XYZ789", "Yamaha", "FZ", 150, LocalDateTime.now().minusMinutes(30));
parqueadero.registrarEntrada(moto);
double costo = parqueadero.registrarSalida("XYZ789");
System.out.println("Costo total: $" + costo);
Extensiones Futuras
- Persistencia de datos en archivos o base de datos.
- Interfaz gráfica para interacción con el usuario.
- Tarifas dinámicas según hora pico o promociones.
