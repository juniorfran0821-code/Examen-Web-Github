# Nombre del proyecto.
portafolio-Web

# Framework utilizado.
Svelte

# Descripción breve.
Esta pagina web se trata de un portafolio web que es responsive y se lo realizo utilizando Svelte.
Esta pagina muestra un poco de mi información personal, habilidades, proyectos y un formulario de contacto 
y adaptable a diferentes dispositivos.

# Pasos de instalación y ejecución.

Ejcutar en el cmd de VSC

npm create vite@latest portafolio-web -- --template svelte

Entrar al proyecto:

cd portafolio-web

Instalar dependencias:

npm install

Ejecutar el proyecto:

npm run dev

# Estructura básica del proyecto.

portafolio-web/
 public/
  src/
     components/
        Navbar.svelte
        Inicio.svelte
        SobreMi.svelte
        Habilidades.svelte
        Proyectos.svelte
        Contacto.svelte
        Footer.svelte
  App.svelte
  app.css
README.md
package.json
vite.config.js