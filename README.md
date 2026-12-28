# 📦 [Nombre del repositorio]

> Breve descripción del proyecto o componente que vive en este repositorio.
**Actualizar este README** — reemplazá el título, descripción y secciones que no apliquen

---

## 📝 Notas del repositorio

> Agregá acá cualquier información específica del proyecto: dependencias necesarias, cómo correr el proyecto localmente, contexto relevante, etc.

---

## 🌿 Estructura de ramas

Este repositorio sigue una convención de dos ramas principales:

| Rama | Propósito |
|------|-----------|
| `main` | Código estable. Nunca se pushea directo. Solo acepta merges via PR aprobada por un docente. |
| `develop` | Rama de integración. Cualquier becario puede hacer merge via PR sin requerir aprobación. |

Las ramas de trabajo se crean a partir de `develop` con nombres descriptivos:

```
feature/nombre-de-la-funcionalidad
fix/descripcion-del-bug
docs/lo-que-se-documenta
```

---

## 🔄 Flujo de trabajo

```
[rama feature] → PR → [develop] → PR → [main]
```

1. Creá tu rama desde `develop`:
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/mi-feature
   ```

2. Trabajá en tu rama y commiteá con mensajes descriptivos:
   ```bash
   git commit -m "feat: agrega validación de formulario"
   ```

3. Abrí una **Pull Request** hacia `develop` cuando terminés
4. Una vez integrado en `develop` y validado, abrir PR hacia `main` unicamente en versiones parciales.

> ⚠️ **Nunca pushear directamente a `main`.** Siempre trabajar desde ramas propias y abrir PR.

---

## 📋 Convención de commits

Usamos una convención simple basada en prefijos:

| Prefijo | Cuándo usarlo |
|---------|---------------|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de bug |
| `docs:` | Cambios en documentación |
| `refactor:` | Refactorización sin cambio de comportamiento |
| `chore:` | Tareas de mantenimiento, dependencias |

---

## 🔗 Recursos
