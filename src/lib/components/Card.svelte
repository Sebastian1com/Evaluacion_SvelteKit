<!-- src/lib/components/Card.svelte -->
<script>
  // Estas son las "variables" que le pasas al componente
  export let nombre = "";
  export let precio = "";
  export let imagen = "";
  export let id = "";
</script>

<div class="card">
  <img src={imagen} alt={nombre} />
  <h3>{nombre}</h3>
  <p class="precio">${precio}</p>
  <a href="/producto/{id}">
    <button>Ver detalles</button>
  </a>
</div>

<style>
  .card {
    border: 1px solid #ddd;
    border-radius: 8px;
    padding: 20px;
    text-align: center;
    background: white;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    transition: transform 0.2s;
  }
  
  .card:hover {
    transform: translateY(-5px);
  }
  
  img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 4px;
  }
  
  h3 {
    margin: 15px 0 10px;
    color: #333;
  }
  
  .precio {
    font-size: 24px;
    color: #2563eb;
    font-weight: bold;
    margin: 10px 0;
  }
  
  button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
  }
  
  button:hover {
    background: #1d4ed8;
  }
</style>