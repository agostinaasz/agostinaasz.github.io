El Arsenal de Maki | Bóveda Zenin

Proyecto académico de e-commerce interactivo desarrollado para la cátedra de **Algoritmos y Estructuras de Datos**. Esta aplicación web simula una bóveda de resguardo y comercialización de "Objetos Malditos" y figuras de colección del universo de *Jujutsu Kaisen*.

Características Principales

- Catálogo Dinámico: Renderizado estructurado de tarjetas de productos divididas por categorías lógicas (Escala Real y Chibis).
- Búsqueda en Tiempo Real: Filtrado secuencial de artículos por nombre.
- Ordenamiento Eficiente: Clasificación del inventario por valor de intercambio utilizando métodos de ordenamiento logarítmicos.
- Carrito de Extracciones: Modal interactivo que simula una pasarela de pagos, calculando totales en tiempo real.
- Gestión de Recursos en la Nube: Integración de imágenes mediante URLs absolutas para un despliegue optimizado y sin dependencias locales.

Algoritmos Implementados

Para resolver la lógica de negocio y la manipulación del inventario, se desarrollaron e integraron los siguientes algoritmos:

Merge Sort (Ordenamiento por Mezcla): Implementado para ordenar el catálogo de productos por precio de manera ascendente o descendente. Se eligió este método por su estabilidad y su complejidad algorítmica de **O(n log n)**, garantizando un rendimiento óptimo al procesar las estructuras de datos.
Búsqueda Secuencial Optimizada: Utilizada en la barra de búsqueda para filtrar los registros del arreglo principal en tiempo real mediante funciones de orden superior (`filter` e `includes`).
Algoritmos de Acumulación y Recorrido: Implementados en la lógica del carrito de compras para iterar sobre el arreglo de elementos seleccionados, sumarizar los precios totales y manipular dinámicamente el DOM.

Estructura de Datos (Ambiente)

El diseño lógico del sistema se basa en la siguiente definición de registros anidados y tipos de datos (Rango y Conjunto) para asegurar la consistencia y congruencia de la información:

```text
AMBIENTE
    Objeto_Maldito = Registro
        Id_Articulo: N(6)
        Nombre_Figura: AN(60)
        
        Detalles_Tecnicos = Registro
            Tipo: ('Escala Real', 'Chibi', 'Diorama', 'Set')
            Material: ('PVC', 'ABS', 'Resina', 'Mixto')
            Altura_cm: 1..100
        FinRegistro
        
        Precio: N(8,2)
        Stock: N(5)
    FinRegistro

    Arch_Boveda: Archivo de Objeto_Maldito ordenado por Id_Articulo
