<script>
  export let pagina;
</script>

<nav>
  <h2>Portafolio</h2>

  <button on:click={() => pagina = 'inicio'}>Inicio</button>
  <button on:click={() => pagina = 'sobremi'}>Sobre mí</button>
  <button on:click={() => pagina = 'habilidades'}>Habilidades</button>
  <button on:click={() => pagina = 'proyectos'}>Proyectos</button>
  <button on:click={() => pagina = 'contacto'}>Contacto</button>
</nav>

<style>
  nav {
    width: 220px;
    min-height: 100vh;
    background: #111827;
    color: white;
    padding: 30px 20px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    position: sticky;
    top: 0;
    height: 100vh;
  }

  h2 {
    color: white;
    margin-bottom: 20px;
  }

  button {
    background: #1f2937;
    color: white;
    border: none;
    padding: 12px 15px;
    border-radius: 10px;
    cursor: pointer;
    text-align: left;
    font-size: 0.95rem;
    font-family: inherit;
    transition: background 0.2s;
  }

  button:hover {
    background: #2563eb;
  }

  @media (max-width: 768px) {
    nav {
      width: 100%;
      min-height: auto;
      height: auto;
      position: relative;
      flex-direction: row;
      flex-wrap: wrap;
      align-items: center;
      padding: 16px;
    }

    h2 { margin-bottom: 0; }
  }
</style>