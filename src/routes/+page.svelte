
<script>
  import Navbar from '$lib/components/Navbar.svelte';
  import Card from '$lib/components/Card.svelte';
  import Button from '$lib/components/Button.svelte';

  // Aquí están tus productos (datos de ejemplo)
  const productos = [
    {
      id: 1,
      nombre: "Laptop Dell XPS 13",
      precio: "1299",
      imagen: "https://images.unsplash.com/photo-1593642632823-8f785ba67e45?w=400"
    },
    {
      id: 2,
      nombre: "iPhone 15 Pro",
      precio: "999",
      imagen: "https://images.unsplash.com/photo-1556656793-08538906a9f8?w=400"
    },
    {
      id: 3,
      nombre: "AirPods Pro",
      precio: "249",
      imagen: "https://images.unsplash.com/photo-1606841837239-c5a1a4a07af7?w=400"
    },
    {
      id: 4,
      nombre: "iPad Air",
      precio: "599",
      imagen: "https://images.unsplash.com/photo-1544244015-0df4b3ffc6b0?w=400"
    },
    {
      id: 5,
      nombre: "MacBook Pro 14",
      precio: "1999",
      imagen: "https://images.unsplash.com/photo-1517336714731-489689fd1ca8?w=400"
    },
    {
      id: 6,
      nombre: "Apple Watch Series 9",
      precio: "399",
      imagen: "https://images.unsplash.com/photo-1579586337278-3befd40fd17a?w=400"
    }
  ];
</script>

<Navbar />

<main>
  <section class="hero">
    <h1>Bienvenido a TechStore</h1>
    <p>Los mejores productos de tecnología al mejor precio</p>
    <Button texto="Ver catálogo completo" tipo="primary" />
  </section>

  <section class="productos">
    <h2>Productos Destacados</h2>
    <div class="grid">
      {#each productos as producto}
        <Card 
          nombre={producto.nombre}
          precio={producto.precio}
          imagen={producto.imagen}
          id={producto.id}
        />
      {/each}
    </div>
  </section>
</main>

<style>
  main {
    min-height: 100vh;
    background: #f1f5f9;
  }

  .hero {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
    text-align: center;
    padding: 80px 20px;
  }

  .hero h1 {
    font-size: 48px;
    margin-bottom: 20px;
  }

  .hero p {
    font-size: 20px;
    margin-bottom: 30px;
  }

  .productos {
    max-width: 1200px;
    margin: 0 auto;
    padding: 60px 20px;
  }

  .productos h2 {
    text-align: center;
    font-size: 36px;
    margin-bottom: 40px;
    color: #1e293b;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 30px;
  }
</style>
