Gente, para organizarnos bien con el CRM vamos a trabajar usando Git + GitHub de forma profesional.
La idea es que NADIE trabaje directamente en `main`.

📌 Flujo de trabajo:

1. Antes de comenzar:

```bash
git checkout main
git pull origin main
```

2. Crear una nueva rama para la tarea:

```bash
git checkout -b feature/nombre
```

Ejemplos:

```bash
git checkout -b feature/login
git checkout -b feature/dashboard
git checkout -b fix/navbar
```

3. Programar normalmente.

4. Guardar cambios:

```bash
git add .
git commit -m "mensaje del cambio"
```

Ejemplo:

```bash
git commit -m "Create login system"
```

5. Subir la rama:

```bash
git push origin nombre-de-la-rama
```

Ejemplo:

```bash
git push origin feature/login
```

6. Luego hacemos Pull Request en GitHub para unirlo a `main`.

⚠️ Importante:

* No trabajar directo en `main`
* Siempre hacer `git pull` antes de comenzar
* Cada feature o arreglo debe tener su propia branch
* `main` siempre debe quedar estable y funcionando

📂 Estructura de ramas:

* `feature/...` → nuevas funcionalidades
* `fix/...` → arreglos de bugs
* `refactor/...` → mejoras de código

Ejemplos:

```bash
feature/clientes
feature/pagos
fix/auth-error
refactor/api
```

Con esto todos podremos trabajar al mismo tiempo sin romper el proyecto.