
<script>
  import Navbar from '$lib/components/Navbar.svelte';
  import Button from '$lib/components/Button.svelte';
</script>

<Navbar />

<main>
  <div class="container">
    <h1>Acerca de TechStore</h1>
    
    <section class="about-content">
      <div class="info-box">
        <h2>🎯 Nuestra Misión</h2>
        <p>
          Ofrecer los mejores productos de tecnología con precios accesibles 
          y un servicio al cliente excepcional. Creemos que la tecnología 
          debe estar al alcance de todos.
        </p>
      </div>

      <div class="info-box">
        <h2>💼 Quiénes Somos</h2>
        <p>
          Somos una tienda especializada en tecnología con más de 10 años 
          de experiencia en el mercado. Trabajamos con las mejores marcas 
          como Apple, Dell, Samsung y más.
        </p>
      </div>

      <div class="info-box">
        <h2>✨ Por Qué Elegirnos</h2>
        <ul>
          <li>Productos 100% originales</li>
          <li>Garantía en todos nuestros productos</li>
          <li>Envío gratis en compras mayores a $500</li>
          <li>Atención personalizada</li>
          <li>Devoluciones sin complicaciones</li>
        </ul>
      </div>

      <div class="cta">
        <h2>¿Listo para comprar?</h2>
        <a href="/">
          <Button texto="Ir a la tienda" tipo="primary" />
        </a>
      </div>
    </section>
  </div>
</main>

<style>
  main {
    min-height: 100vh;
    background: #f1f5f9;
    padding: 40px 20px;
  }

  .container {
    max-width: 900px;
    margin: 0 auto;
  }

  h1 {
    text-align: center;
    font-size: 42px;
    color: #1e293b;
    margin-bottom: 40px;
  }

  .about-content {
    display: flex;
    flex-direction: column;
    gap: 30px;
  }

  .info-box {
    background: white;
    padding: 30px;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  }

  .info-box h2 {
    color: #2563eb;
    font-size: 28px;
    margin-bottom: 15px;
  }

  .info-box p {
    font-size: 18px;
    line-height: 1.6;
    color: #475569;
  }

  .info-box ul {
    font-size: 18px;
    line-height: 1.8;
    color: #475569;
  }

  .info-box li {
    margin-bottom: 10px;
  }

  .cta {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    padding: 40px;
    border-radius: 8px;
    text-align: center;
    color: white;
  }

  .cta h2 {
    margin-bottom: 20px;
    font-size: 32px;
  }
</style>