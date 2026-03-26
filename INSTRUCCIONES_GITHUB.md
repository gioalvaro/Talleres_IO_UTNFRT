# 📤 Instrucciones para Subir a GitHub

## Opción 1: Desde Terminal (Recomendado)

```bash
cd ~/Talleres_IO_UTNFRT

# Inicializar repositorio git
git init
git config user.name "Gio Alvaro"
git config user.email "gioalvaro@gmail.com"

# Agregar repositorio remoto
git remote add origin https://github.com/gioalvaro/Talleres_IO_UTNFRT.git

# Agregar todos los archivos
git add .

# Hacer commit
git commit -m "Add talleres and materials for Investigacion Operativa - UTN FRT

- 9 workshop modules (Talleres)
- Theoretical guides
- README for students
- Data files"

# Push a GitHub
git branch -M main
git push -u origin main
```

## Opción 2: Desde GitHub Desktop

1. Abrir GitHub Desktop
2. File → Clone Repository
3. Seleccionar: `gioalvaro/Talleres_IO_UTNFRT`
4. Clonar en una ubicación temporal
5. Copiar contenido de `~/Talleres_IO_UTNFRT` al repositorio clonado
6. Hacer commit y push desde GitHub Desktop

## Opción 3: Desde la Web de GitHub

1. Ir a https://github.com/gioalvaro/Talleres_IO_UTNFRT
2. Hacer clic en "Add file" → "Upload files"
3. Cargar cada carpeta de talleres

---

**Nota:** La Opción 1 es la más rápida y recomendada.
