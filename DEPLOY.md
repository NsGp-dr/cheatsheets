# 🚀 Guía de Despliegue en GitHub Pages

## Pasos para subir tu repositorio de Cheat Sheets

### 1️⃣ Preparar el repositorio local

```bash
# Navega a donde quieres crear tu repositorio
cd ~/Documentos  # o la carpeta que prefieras

# Crea la carpeta del proyecto
mkdir cheatsheets
cd cheatsheets

# Copia todos los archivos que generamos:
# - index.html
# - integracion.html
# - README.md
# - .gitignore
```

### 2️⃣ Inicializar Git

```bash
# Inicializa el repositorio
git init

# Agrega todos los archivos
git add .

# Haz el primer commit
git commit -m "🎉 Primer commit: Cheat sheet de Integración"
```

### 3️⃣ Crear repositorio en GitHub

1. Ve a [GitHub](https://github.com)
2. Click en el botón **"+"** (arriba derecha) → **"New repository"**
3. Configura:
   - **Repository name**: `cheatsheets`
   - **Description**: "Colección de cheat sheets de matemáticas y ciencias"
   - **Public** ✅ (para GitHub Pages gratuito)
   - **NO** marques "Add a README file" (ya lo tenemos)
4. Click en **"Create repository"**

### 4️⃣ Conectar con GitHub

```bash
# Agrega el remote (reemplaza TU-USUARIO con tu nombre de usuario)
git remote add origin https://github.com/NsGp-dr/cheatsheets.git

# Cambia el nombre de la rama principal a 'main' (si es necesario)
git branch -M main

# Sube los archivos
git push -u origin main
```

### 5️⃣ Activar GitHub Pages

1. En tu repositorio de GitHub, ve a **Settings** (Configuración)
2. En el menú lateral izquierdo, click en **Pages**
3. En "Source" (Fuente):
   - **Branch**: Selecciona `main`
   - **Folder**: Selecciona `/ (root)`
4. Click en **Save**
5. Espera 1-2 minutos

¡Tu sitio estará disponible en: `https://nsgp-dr.github.io/cheatsheets/`

### 6️⃣ Verificar el despliegue

Después de 1-2 minutos:
1. Refresca la página de Settings → Pages
2. Verás un mensaje: **"Your site is live at https://nsgp-dr.github.io/cheatsheets/"**
3. Click en el enlace para ver tu sitio

---

## 📝 Comandos útiles para el futuro

### Agregar nuevos cheat sheets

```bash
# Crea tu nuevo archivo (ejemplo: derivadas.html)
# Edita index.html para agregar el enlace

# Guarda los cambios
git add .
git commit -m "✨ Agrega cheat sheet de Derivadas"
git push
```

### Ver el estado de tus archivos

```bash
git status
```

### Ver el historial de commits

```bash
git log --oneline
```

### Actualizar desde GitHub (si editas en la web)

```bash
git pull
```

---

## ⚠️ Solución de Problemas

### Error: "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/NsGp-dr/cheatsheets.git
```

### Error: "failed to push"
```bash
git pull --rebase
git push
```

### Los cambios no se reflejan en el sitio
- Espera 2-5 minutos después del push
- Verifica en Settings → Pages que esté activo
- Limpia la caché del navegador (Ctrl+Shift+R o Cmd+Shift+R)

---

## 🎨 Próximos pasos

1. **Personaliza el README**: Edita README.md con tu información
2. **Agrega más cheat sheets**: Crea nuevos archivos HTML
3. **Comparte**: Envía el link a tus estudiantes
4. **Mejora continua**: Acepta feedback y actualiza el contenido

---

## 📱 Estructura recomendada para nuevos cheat sheets

```
cheatsheets/
├── index.html              ← Página principal
├── integracion.html        ← Cheat sheet 1
├── derivadas.html          ← Cheat sheet 2 (nuevo)
├── limites.html           ← Cheat sheet 3 (nuevo)
├── assets/                 ← (opcional) Imágenes, fuentes, etc.
│   ├── css/
│   └── images/
└── README.md
```

---

💡 **Tip**: Cuando agregues un nuevo cheat sheet, actualiza también:
1. `index.html` - Agrega la tarjeta en la sección correspondiente
2. `README.md` - Marca como completado en la lista
3. El contador en `index.html` (stats section)

¡Éxito con tu repositorio! 🚀
