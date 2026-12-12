# Guía para activar tu perfil de GitHub

GitHub solo muestra un README en tu perfil si está en un repositorio **con el mismo nombre que tu usuario**. Tu usuario es `fernandatc17`, así que el perfil debe vivir en **`fernandatc17/fernandatc17`** (ese repositorio ya existe en tu cuenta).

## 1. Copia los archivos al repositorio del perfil

Copia a `fernandatc17/fernandatc17`, respetando las carpetas:

```
README.md
assets/banner-dark.svg
assets/banner-light.svg
.github/workflows/metrics.yml
.github/workflows/snake.yml
```

> Si algún día cambias tu usuario de GitHub (por ejemplo, a `AbigailTiclavilca`), reemplaza `fernandatc17` en el `README.md` y en `metrics.yml`, y usa un repositorio con el nuevo nombre.

## 2. Completa tus datos

En `README.md` busca el símbolo ✏️ y cambia:

- `TU-USUARIO` → tu usuario de LinkedIn.
- `tu-correo@ejemplo.com` (aparece **dos** veces) → tu correo profesional.
- El enlace `#` del botón **CV / Portafolio** → el enlace a tu CV (o borra esa línea).
- Revisa las líneas `formación` e `idiomas` del bloque “Sobre mí”.

## 3. Crea el token para las métricas

El gráfico grande de actividad lo genera [lowlighter/metrics](https://github.com/lowlighter/metrics) y necesita un token:

1. Entra a **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token**.
2. Nombre: `metrics`. Expiración: la que prefieras. Permisos: marca solo **`read:user`** (y `repo` si quieres que cuente también tus repos privados).
3. Copia el token.
4. En el repositorio `fernandatc17/fernandatc17` ve a **Settings → Secrets and variables → Actions → New repository secret**. Nombre: `METRICS_TOKEN`, valor: el token.

## 4. Da permiso de escritura a las Actions

En `fernandatc17/fernandatc17` → **Settings → Actions → General → Workflow permissions** → elige **Read and write permissions** → **Save**.

## 5. Ejecuta los workflows por primera vez

Pestaña **Actions** → ejecuta **“Métricas del perfil”** y **“Serpiente de contribuciones”** con **Run workflow**. Al terminar:

- se crea `github-metrics.svg` en la rama principal, y
- la serpiente se publica en la rama `output`.

Después se actualizan solos todos los días.

## 6. Fija tus mejores repositorios

En tu perfil → **Customize your pins** → elige hasta 6. Sugerencia: `Examen3-Web-Next`, `task-manager`, `petclinic`, `V1_BACJKEND_EDU`, y los de equipo donde participaste. Antes de fijarlos, vale la pena:

- darles un **nombre descriptivo** (por ejemplo `Examen3-Web-Next` → `farmacia-fullstack-nextjs`); GitHub redirige los enlaces antiguos, pero actualiza el README;
- escribir una **descripción** y **topics** (`spring-boot`, `nextjs`, `prisma`…);
- agregar al README de cada proyecto una captura de pantalla y cómo ejecutarlo.

Los repos con nombres tipo `Lab02`, `semana09-web` o `Examen-nube` no los fijes: puedes archivarlos o dejarlos tal cual.

## 7. Completa tu perfil

En **Settings → Public profile**: foto profesional, nombre completo, una bio corta (p. ej. *“Full Stack Developer · Java · Spring Boot · React”*), ubicación **Lima, Perú** y el enlace a LinkedIn. Activa también **Include private contributions on my profile** para que tu gráfico refleje todo tu trabajo.
