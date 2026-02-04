# inventario-de-farmacia-POO-FDCD
tarrea poo fdcd
// Inventario de farmacia - práctica previa a POO

const readline = require("readline");

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout,
});

// Diccionario (objeto) para inventario
const inventario = {};

// Arreglo para ventas del día
const ventas = [];

function preguntar(texto) {
    return new Promise((resolve) => {
        rl.question(texto, (respuesta) => resolve(respuesta));
    });
}

function normalizar(nombre) {
    return String(nombre || "").trim().toLowerCase();
}

function esEnteroNoNegativo(n) {
    return Number.isInteger(n) && n >= 0;
}

function esEnteroPositivo(n) {
    return Number.isInteger(n) && n > 0;
}

function esNumeroPositivo(n) {
    return Number.isFinite(n) && n > 0;
}

// 1) Registrar
function registrarMedicamento(nombre, cantidad, precio) {
    const key = normalizar(nombre);

    if (!key) {
        console.log("Nombre inválido.");
        return;
    }
    if (!esEnteroNoNegativo(cantidad)) {
        console.log("Cantidad inválida. Debe ser entero >= 0.");
        return;
    }
    if (!esNumeroPositivo(precio)) {
        console.log("Precio inválido. Debe ser número > 0.");
        return;
    }

    if (inventario[key]) {
        inventario[key].cantidad += cantidad;
        inventario[key].precio = precio;
        console.log("Medicamento actualizado correctamente.");
    } else {
        inventario[key] = { nombre: key, cantidad, precio };
        console.log("Medicamento registrado correctamente.");
    }
}

// 2) Consultar
function consultarInventario() {
    const lista = Object.values(inventario);

    if (lista.length === 0) {
        console.log("El inventario está vacío.");
        return;
    }

    lista.sort((a, b) => a.nombre.localeCompare(b.nombre));

    console.log("\nINVENTARIO:");
    console.log("----------------------------------------------");
    console.log("Nombre\t\tCantidad\tPrecio");
    console.log("----------------------------------------------");

    for (const med of lista) {
        const nombreCol = med.nombre.length < 8 ? med.nombre + "\t\t" : med.nombre + "\t";
        console.log(`${nombreCol}${med.cantidad}\t\t${med.precio}`);
    }

    console.log("----------------------------------------------");
}

// 3) Vender
function venderMedicamento(nombre, cantidad) {
    const key = normalizar(nombre);

    if (!key) {
        console.log("Nombre inválido.");
        return;
    }

    const med = inventario[key];
    if (!med) {
        console.log("El medicamento no existe.");
        return;
    }

    if (!esEnteroPositivo(cantidad)) {
        console.log("Cantidad inválida. Debe ser entero > 0.");
        return;
    }

    if (med.cantidad < cantidad) {
        console.log(`Stock insuficiente. Disponible: ${med.cantidad}`);
        return;
    }

    med.cantidad -= cantidad;

    const total = Number((cantidad * med.precio).toFixed(2));
    ventas.push({
        nombre: key,
        cantidad,
        precioUnitario: med.precio,
        total,
        fecha: new Date().toLocaleString(),
    });

    console.log(`Venta realizada. Total: ${total}`);
}

// 4) Total ventas
function mostrarTotalVentas() {
    if (ventas.length === 0) {
        console.log("No hay ventas registradas.");
        return;
    }

    let totalDia = 0;
    for (const v of ventas) totalDia += v.total;

    console.log(`Total vendido hoy: ${Number(totalDia.toFixed(2))}`);

    console.log("\nDetalle de ventas:");
    console.log("----------------------------------------------");
    console.log("Medicamento\tCantidad\tP.Unit\t\tTotal");
    console.log("----------------------------------------------");

    for (const v of ventas) {
        const nombreCol = v.nombre.length < 10 ? v.nombre + "\t\t" : v.nombre + "\t";
        console.log(`${nombreCol}${v.cantidad}\t\t${v.precioUnitario}\t\t${v.total}`);
    }

    console.log("----------------------------------------------");
}

function mostrarMenu() {
    console.log("\n====== FARMACIA ======");
    console.log("1. Registrar medicamento");
    console.log("2. Consultar inventario");
    console.log("3. Vender medicamento");
    console.log("4. Mostrar total de ventas");
    console.log("5. Salir");
}

async function main() {
    let salir = false;

    while (!salir) {
        mostrarMenu();
        const opcion = Number(await preguntar("Elige una opción (1-5): "));

        switch (opcion) {
            case 1: {
                const nombre = await preguntar("Nombre del medicamento: ");
                const cantidad = Number(await preguntar("Cantidad (entero >= 0): "));
                const precio = Number(await preguntar("Precio (numero > 0): "));
                registrarMedicamento(nombre, cantidad, precio);
                break;
            }

            case 2:
                consultarInventario();
                break;

            case 3: {
                const nombre = await preguntar("Medicamento a vender: ");
                const cantidad = Number(await preguntar("Cantidad a vender (entero > 0): "));
                venderMedicamento(nombre, cantidad);
                break;
            }

            case 4:
                mostrarTotalVentas();
                break;

            case 5:
                salir = true;
                console.log("Saliendo del sistema...");
                break;

            default:
                console.log("Opción inválida.");
        }
    }

    rl.close();
}

main();
