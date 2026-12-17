# Exámenes Universae

Tests interactivos de las tres pruebas semestrales del Grado Superior en
Administración y Finanzas (Universae), para estudiar de cara a los exámenes
presenciales.

## Qué contiene

- `index.html` — página de inicio con enlaces a las tres asignaturas.
- `comunicacion.html` — Comunicación y atención al cliente (40 preguntas).
- `gestion.html` — Gestión de la documentación jurídica y empresarial (40 preguntas).
- `ofimatica.html` — Ofimática y proceso de la información (40 preguntas).

Cada test corrige al instante: al tocar una opción se marca en verde la
correcta (y en rojo la elegida si fallaste) y la nota se actualiza al momento.
La puntuación por defecto es la del examen presencial: +0,25 por acierto,
-0,08 por fallo y 0 en blanco, sobre 10. También se puede cambiar a escalas
sobre 40 desde el desplegable.

## Cómo abrirlo

Abre `index.html` en cualquier navegador (también en el móvil). No necesita
internet ni instalación: todo va en los propios archivos HTML.

## Cómo subirlo a GitHub Pages

1. Crea un repositorio en GitHub (por ejemplo, `examenes-universae`).
2. Sube estos archivos a la raíz del repositorio:

   ```bash
   git init
   git add .
   git commit -m "Tests de las pruebas semestrales de Universae"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/examenes-universae.git
   git push -u origin main
   ```

3. En GitHub, entra en **Settings → Pages**, elige la rama `main` y la
   carpeta raíz (`/ (root)`) y guarda.
4. En unos minutos la web estará en
   `https://TU-USUARIO.github.io/examenes-universae/`, lista para abrirla
   desde el iPhone y guardarla en la pantalla de inicio.
