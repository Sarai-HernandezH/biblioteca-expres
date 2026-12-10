# Biblioteca Exprés

Aplicación web con Nginx (web), API en Flask/Python (api) y base de datos PostgreSQL (db) orquestada con Docker Compose.

## Requisitos
- Equipo Linux con Docker, Docker Compose y Git.
- Puerto local 127.0.0.1:8080 disponible.

## Preparación de .env
Crea tu archivo .env local a partir de .env.example (.env está excluido en .gitignore y no se sube al repositorio):
- Comando: cp .env.example .env

## Arranque y URL
Valida la configuración y levanta los servicios:
- Comando: sudo docker compose config --quiet
- Comando: sudo docker compose up -d --build
- Comando: sudo docker compose ps

Abre http://127.0.0.1:8080 en el navegador (solo web publica puerto en el equipo).

## Comprobación y persistencia
1. Añade un libro desde el formulario web y comprueba que aparece en la lista.
2. Recrea contenedores y redes sin borrar el volumen libros:
- Comando: sudo docker compose down
- Comando: sudo docker compose up -d
- Comando: sudo docker compose ps
3. Recarga http://127.0.0.1:8080 y comprueba que el libro sigue guardado.

## Parada y limpieza
- Detener o eliminar contenedores y redes conservando el volumen libros: sudo docker compose down
- Nota: no uses -v en docker compose down para no borrar el volumen libros.

## Evidencias

### 1. Diagnóstico y recuperación de la API
- Síntoma: el contenedor api se detuvo al arrancar (Exited 1) mientras db quedaba Up (healthy).
- Línea del log: KeyError: 'DB_HOST'
- Causa: errata DB_HOTS: db en compose.yaml frente a os.environ["DB_HOST"] en app.py.
- Cambio: se corrigió DB_HOTS: db a DB_HOST: db en compose.yaml.
- Prueba de recuperación: urllib.request.urlopen("http://localhost:8000/libros", b"titulo=Prueba&autor=Equipo").status devolvió 200 y http://localhost:8000/ mostró Prueba — Equipo en el HTML.

### 2. Persistencia del mismo libro antes y después
- Antes: se añadió el libro de prueba en http://127.0.0.1:8080 y se verificó en la lista.
- Después: tras sudo docker compose down y sudo docker compose up -d, el mismo libro continuó visible al recargar http://127.0.0.1:8080, con el volumen libros conservado y solo web exponiendo 127.0.0.1:8080->80/tcp.

## Respuestas breves
- Síntoma vs. causa y localhost: el fallo de arranque con KeyError: 'DB_HOST' fue el síntoma; la errata DB_HOTS: db en compose.yaml, la causa. localhost dentro de api apunta al propio contenedor api, mientras que PostgreSQL vive en otro contenedor y se alcanza por su nombre de servicio db en la red datos.
- Puerto de Nginx, volumen y bind mount: solo se publica 127.0.0.1:8080:80 en web para exponer la entrada web y mantener db aislada en la red datos. El volumen libros conserva los datos de PostgreSQL (/var/lib/postgresql/data) al recrear contenedores, y el bind mount ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro monta la configuración del proxy desde el equipo en solo lectura.
