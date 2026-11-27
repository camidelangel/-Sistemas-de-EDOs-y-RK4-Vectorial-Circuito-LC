# Actividad Tema 6.3: Sistemas de EDOs y RK4 Vectorial (Circuito RLC)

## Descripción

Este proyecto implementa el método numérico de Runge-Kutta de cuarto orden (RK4) en forma vectorial para resolver el sistema de
ecuaciones diferenciales de un circuito RLC serie.

El circuito tiene los siguientes valores:

- Inductancia (L): 1 H
- Resistencia (R): 0.4 Ω
- Capacitancia (C): 1 F
- Carga inicial: 1.0 C
- Corriente inicial: 0.0 A
- Tamaño de paso (h): 0.2
- Número de puntos adicionales: 25

## Archivos del proyecto

- `RK4CircuitoRLC.java`: contiene la implementación del método RK4 vectorial y el sistema de ecuaciones diferenciales del circuito RLC.

## Requisitos

- Tener instalado Java JDK.
- Contar con una terminal o consola de comandos.
- Tener Git instalado para clonar el repositorio.

## Clonar el repositorio

Desde la terminal, ejecutar:

```bash
git clone URL_DE_TU_REPOSITORIO
```

Entrar a la carpeta del proyecto:

```bash
cd https://github.com/camidelangel/-Sistemas-de-EDOs-y-RK4-Vectorial-Circuito-LC.git
```

## Compilación

Para compilar el programa, ejecutar:

```bash
javac RK4CircuitoRLC.java
```

## Ejecución

Para ejecutar el programa, utilizar:

```bash
java RK4CircuitoRLC
```

## Funcionamiento

El programa calcula la carga y la corriente del circuito RLC utilizando el método Runge-Kutta de cuarto orden.

Se calculan 25 puntos adicionales a partir de las condiciones iniciales. Los resultados muestran:

- Número de iteración.
- Tiempo.
- Carga eléctrica.
- Corriente eléctrica.

## Experimentos

El tamaño de paso puede modificarse directamente en el código para observar su efecto en los resultados.

Los valores propuestos en la actividad son:

- h = 0.2
- h = 0.1
- h = 0.05

## Evidencia de ejecución

En este apartado se coloca una captura de pantalla de la terminal mostrando la compilación y ejecución correcta del programa, 
junto con los resultados obtenidos.

## Datos

Camila amor del angel cervantes

sistemas computacionales 3ro "B"

Métodos numericos

Víctor Hugo Vázquez Herrera 

