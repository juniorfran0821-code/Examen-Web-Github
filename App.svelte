* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', sans-serif;
}

body {
  background: #f3f4f6;
}

.app {
  display: flex;
  min-height: 100vh;
}

.contenido {
  flex: 1;
  padding: 40px;
}

section {
  animation: fade 0.3s ease;
}
@keyframes fade {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}
.tarjetas {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  margin-top: 20px;
}
.tarjeta {
  background: white;
  padding: 20px;
  border-radius: 15px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}
h1 {
  margin-bottom: 20px;
  color: #111827;
}
h2 {
  margin-bottom: 20px;
  color: #2563eb;
}
p {
  line-height: 1.6;
}
.btn {
  display: inline-block;
  margin-top: 20px;
  background: #2563eb;
  color: white;
  padding: 12px 20px;
  border-radius: 10px;
  text-decoration: none;
}
@media (max-width: 768px) {
  .app { flex-direction: column; }
  .contenido { padding: 20px; }
}