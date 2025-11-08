
<script>
  import { page } from '$app/stores';
  import Navbar from '$lib/components/Navbar.svelte';
  import Button from '$lib/components/Button.svelte';

  
  $: id = $page.params.id;

  
  const productos = [
    {
      id: 1,
      nombre: "Laptop Dell XPS 13",
      precio: "1299",
      imagen: "https://images.unsplash.com/photo-1593642632823-8f785ba67e45?w=800",
      descripcion: "Potente laptop ultraligera con procesador Intel Core i7, 16GB RAM y 512GB SSD. Perfecta para profesionales y estudiantes.",
      caracteristicas: [
        "Procesador Intel Core i7 de 11va generación",
        "16GB de RAM DDR4",
        "512GB SSD NVMe",
        "Pantalla 13.3\" Full HD",
        "Peso: 1.2 kg"
      ]
    },
    {
      id: 2,
      nombre: "iPhone 15 Pro",
      precio: "999",
      imagen:  "https://images.unsplash.com/photo-1556656793-08538906a9f8?w=400",
      descripcion: "El iPhone más avanzado con chip A17 Pro, cámara de 48MP y diseño en titanio. La mejor experiencia móvil del mercado.",
      caracteristicas: [
        "Chip A17 Pro",
        "Cámara principal de 48MP",
        "Pantalla Super Retina XDR de 6.1\"",
        "Diseño en titanio",
        "USB-C"
      ]
    },
    {
      id: 3,
      nombre: "AirPods Pro",
      precio: "249",
      imagen: "https://images.unsplash.com/photo-1606841837239-c5a1a4a07af7?w=800",
      descripcion: "Auriculares inalámbricos con cancelación activa de ruido y audio espacial. Sonido premium para tu día a día.",
      caracteristicas: [
        "Cancelación activa de ruido",
        "Audio espacial",
        "Resistentes al agua (IPX4)",
        "Hasta 6 horas de batería",
        "Estuche de carga inalámbrica"
      ]
    },
    {
      id: 4,
      nombre: "iPad Air",
      precio: "599",
      imagen: "https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?w=800",
      descripcion: "Tablet versátil con chip M1, perfecta para trabajo y entretenimiento. Compatible con Apple Pencil y Magic Keyboard.",
      caracteristicas: [
        "Chip M1",
        "Pantalla Liquid Retina de 10.9\"",
        "Compatible con Apple Pencil (2da gen)",
        "Cámara frontal de 12MP",
        "Wi-Fi 6 y 5G"
      ]
    },
    {
      id: 5,
      nombre: "MacBook Pro 14",
      precio: "1999",
      imagen: "https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=800",
      descripcion: "La laptop profesional definitiva con chip M3 Pro. Rendimiento extremo para creadores de contenido y desarrolladores.",
      caracteristicas: [
        "Chip M3 Pro",
        "18GB de RAM unificada",
        "512GB SSD",
        "Pantalla Liquid Retina XDR de 14.2\"",
        "Hasta 18 horas de batería"
      ]
    },
    {
      id: 6,
      nombre: "Apple Watch Series 9",
      precio: "399",
      imagen: "https://images.unsplash.com/photo-1579586337278-3befd40fd17a?w=800",
      descripcion: "Smartwatch con monitoreo avanzado de salud y fitness. Tu compañero perfecto para un estilo de vida activo.",
      caracteristicas: [
        "Chip S9",
        "Pantalla Always-On Retina",
        "Monitoreo de ritmo cardíaco y oxígeno",
        "Resistente al agua hasta 50m",
        "Detección de caídas y accidentes"
      ]
    }
  ];

  
  $: producto = productos.find(p => p.id == id);
</script>

<Navbar />

<main>
  {#if producto}
    <div class="container">
      <div class="producto-detalle">
        <div class="imagen">
          <img src={producto.imagen} alt={producto.nombre} />
        </div>
        
        <div class="info">
          <h1>{producto.nombre}</h1>
          <p class="precio">${producto.precio}</p>
          <p class="descripcion">{producto.descripcion}</p>
          
          <div class="caracteristicas">
            <h3>Características principales:</h3>
            <ul>
              {#each producto.caracteristicas as caracteristica}
                <li>{caracteristica}</li>
              {/each}
            </ul>
          </div>

          <div class="acciones">
            <Button texto="Agregar al carrito" tipo="primary" />
            <a href="/">
              <Button texto="Volver a la tienda" tipo="secondary" />
            </a>
          </div>
        </div>
      </div>
    </div>
  {:else}
    <div class="container error">
      <h1>❌ Producto no encontrado</h1>
      <p>El producto con ID {id} no existe en nuestro catálogo.</p>
      <a href="/">
        <Button texto="Volver al inicio" tipo="primary" />
      </a>
    </div>
  {/if}
</main>

<style>
  main {
    min-height: 100vh;
    background: #f1f5f9;
    padding: 40px 20px;
  }

  .container {
    max-width: 1200px;
    margin: 0 auto;
  }

  .producto-detalle {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    background: white;
    padding: 40px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  }

  .imagen img {
    width: 100%;
    border-radius: 8px;
  }

  .info h1 {
    font-size: 36px;
    color: #1e293b;
    margin-bottom: 20px;
  }

  .precio {
    font-size: 42px;
    color: #2563eb;
    font-weight: bold;
    margin-bottom: 20px;
  }

  .descripcion {
    font-size: 18px;
    line-height: 1.6;
    color: #475569;
    margin-bottom: 30px;
  }

  .caracteristicas {
    margin-bottom: 30px;
  }

  .caracteristicas h3 {
    font-size: 22px;
    color: #1e293b;
    margin-bottom: 15px;
  }

  .caracteristicas ul {
    list-style: none;
    padding: 0;
  }

  .caracteristicas li {
    padding: 10px 0;
    padding-left: 25px;
    position: relative;
    color: #475569;
    font-size: 16px;
  }

  .caracteristicas li:before {
    content: "✓";
    position: absolute;
    left: 0;
    color: #22c55e;
    font-weight: bold;
  }

  .acciones {
    display: flex;
    gap: 15px;
  }

  .error {
    text-align: center;
    padding: 80px 20px;
  }

  .error h1 {
    font-size: 42px;
    color: #ef4444;
    margin-bottom: 20px;
  }

  .error p {
    font-size: 20px;
    color: #64748b;
    margin-bottom: 30px;
  }

  @media (max-width: 768px) {
    .producto-detalle {
      grid-template-columns: 1fr;
      gap: 30px;
    }
  }
</style>