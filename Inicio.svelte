<section>
  <h1>Contacto</h1>
  <p>Contactame.</p>

  <form on:submit|preventDefault>
    <input type="text"  placeholder="Tu nombre" />
    <input type="email" placeholder="Tu correo" />
    <textarea rows="5"  placeholder="Tu mensaje"></textarea>
    <button type="submit">Enviar</button>
  </form>
</section>

<style>
  p { margin-bottom: 20px; }

  form {
    display: flex;
    flex-direction: column;
    gap: 14px;
    max-width: 520px;
  }

  input,
  textarea {
    padding: 13px 15px;
    border: 1.5px solid #e5e7eb;
    border-radius: 8px;
    font-family: inherit;
    font-size: 0.95rem;
    background: white;
    outline: none;
    transition: border 0.2s;
  }

  input:focus,
  textarea:focus {
    border-color: #2563eb;
  }

  button {
    background: #2563eb;
    color: white;
    border: none;
    padding: 13px;
    border-radius: 8px;
    font-size: 1rem;
    font-family: inherit;
    cursor: pointer;
  }

  button:hover {
    background: #1d4ed8;
  }
</style>