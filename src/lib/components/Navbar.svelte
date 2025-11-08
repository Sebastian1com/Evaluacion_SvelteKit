<!-- src/lib/components/Navbar.svelte -->
<nav>
  <div class="container">
    <h1>TechStore 🖥️</h1>
    <ul>
      <li><a href="/">Inicio</a></li>
      <li><a href="/about">Acerca de</a></li>
    </ul>
  </div>
</nav>

<style>
  nav {
    background: #1e293b;
    padding: 20px 0;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  }
  
  .container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 20px;
  }
  
  h1 {
    color: white;
    margin: 0;
    font-size: 28px;
  }
  
  ul {
    list-style: none;
    display: flex;
    gap: 30px;
    margin: 0;
    padding: 0;
  }
  
  a {
    color: white;
    text-decoration: none;
    font-size: 18px;
    transition: color 0.3s;
  }
  
  a:hover {
    color: #60a5fa;
  }
</style>