# Sistema de Ventas e Inventario en C++

Este proyecto implementa un sistema básico de **gestión de productos** y **proceso de ventas** utilizando **archivos binarios** en C++.  
Permite registrar, listar, buscar, modificar y desactivar productos, así como registrar ventas con múltiples productos, aplicar descuentos e IVA, y descontar stock automáticamente.

---

## Objetivo
Desarrollar un módulo funcional que simule la administración de productos y ventas, aplicando:
- **Structs**
- **Funciones y procedimientos**
- **Validaciones**
- **Persistencia con archivos binarios**

---

## Archivos utilizados
- `productos.dat` → almacena la información de los productos.
- `ventas.dat` → almacena las ventas registradas.

---

## Estructuras principales

```cpp
struct Productos {
    int id;
    char nombre[40];
    char categoria[30];
    int stock;
    float precio;
    bool estado;
};

struct Ventas {
    char cliente[50];
    int tipopago;
    int numProductos;
    char productos[10][40];
    int cantidades[10];
    double precios[10];
    double subtotales[10];
    double subtotal;
    double descuento;
    double iva;
    double total;
};