<script setup>
const productos = ref([]);
const cantidades = ref({});
const mensaje = ref("");

const nuevo = ref({
  nombre: "",
  precio: null,
  stock: null,
});

async function cargarProductos() {
  productos.value = await $fetch("/api/productos");
}

async function agregarProducto() {
  await $fetch("/api/productos", {
    method: "POST",
    body: nuevo.value,
  });
  nuevo.value = { nombre: "", precio: null, stock: null };
  mensaje.value = "Producto agregado";
  await cargarProductos();
  setTimeout(() => (mensaje.value = ""), 2000);
}

async function realizarVenta(id) {
  const cantidad = cantidades.value[id];
  await $fetch(`/api/venta/${id}/${cantidad}`, { method: "POST" });
  cantidades.value[id] = null;
  mensaje.value = "Venta realizada, esperando actualización de stock...";

  // delay para que el kafka consumer procese el mensaje
  setTimeout(async () => {
    await cargarProductos();
    mensaje.value = "Stock actualizado";
    setTimeout(() => (mensaje.value = ""), 2000);
  }, 1000);
}

onMounted(() => cargarProductos());
</script>

<template>
  <div class="min-h-screen bg-gray-100 py-10 px-4">
    <div class="max-w-3xl mx-auto">
      <h1 class="text-2xl font-bold text-gray-800 mb-6">
        Gestión de productos
      </h1>
      <div
        v-if="mensaje"
        class="mb-4 rounded-md bg-gray-300 px-4 py-2 text-sm text-gray-700"
      >
        {{ mensaje }}
      </div>

      <section class="rounded-lg border border-gray-300 bg-gray-200 p-6 mb-8">
        <h2 class="text-lg font-semibold text-gray-700 mb-4">
          Agregar Producto
        </h2>
        <form
          @submit.prevent="agregarProducto"
          class="flex flex-wrap items-end gap-3"
        >
          <input
            v-model="nuevo.nombre"
            placeholder="Nombre"
            required
            class="flex-1 min-w-[120px] rounded-md border border-gray-300 bg-white px-3 py-2 text-sm text-gray-800 placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-gray-400"
          />
          <input
            v-model="nuevo.precio"
            type="number"
            step="0.01"
            placeholder="Precio"
            required
            class="w-28 rounded-md border border-gray-300 bg-white px-3 py-2 text-sm text-gray-800 placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-gray-400"
          />
          <input
            v-model="nuevo.stock"
            type="number"
            placeholder="Stock"
            required
            class="w-24 rounded-md border border-gray-300 bg-white px-3 py-2 text-sm text-gray-800 placeholder-gray-400 focus:outline-none focus:ring-2 focus:ring-gray-400"
          />
          <button
            type="submit"
            class="rounded-md bg-gray-600 px-4 py-2 text-sm font-medium text-white hover:bg-gray-500 transition-colors"
          >
            Agregar
          </button>
        </form>
      </section>

      <section class="rounded-lg border border-gray-300 bg-white p-6">
        <h2 class="text-lg font-semibold text-gray-700 mb-4">
          Lista de Productos
        </h2>
        <table class="w-full text-sm text-left text-gray-700">
          <thead>
            <tr
              class="border-b-2 border-gray-300 text-gray-600 uppercase text-xs"
            >
              <th class="py-2 pr-4">ID</th>
              <th class="py-2 pr-4">Nombre</th>
              <th class="py-2 pr-4">Precio</th>
              <th class="py-2 pr-4">Stock</th>
              <th class="py-2">Venta</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="p in productos"
              :key="p.id"
              class="border-b border-gray-200 hover:bg-gray-50"
            >
              <td class="py-2 pr-4">{{ p.id }}</td>
              <td class="py-2 pr-4">{{ p.nombre }}</td>
              <td class="py-2 pr-4">{{ p.precio }}</td>
              <td class="py-2 pr-4">{{ p.stock }}</td>
              <td class="py-2 flex items-center gap-2">
                <input
                  v-model.number="cantidades[p.id]"
                  type="number"
                  min="1"
                  :max="p.stock"
                  placeholder="Cant."
                  class="w-20 rounded-md border border-gray-300 bg-white px-2 py-1 text-sm focus:outline-none focus:ring-2 focus:ring-gray-400"
                />
                <button
                  @click="realizarVenta(p.id)"
                  :disabled="!cantidades[p.id] || cantidades[p.id] > p.stock"
                  class="rounded-md bg-gray-600 px-3 py-1 text-sm text-white hover:bg-gray-500 disabled:opacity-40 disabled:cursor-not-allowed transition-colors"
                >
                  Vender
                </button>
              </td>
            </tr>
          </tbody>
        </table>
        <p v-if="!productos.length" class="text-gray-400 text-sm mt-4">
          No hay productos.
        </p>
      </section>
    </div>
  </div>
</template>
