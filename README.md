# arcana-play
ARCANA — Playable Prototype

## Actualizar la versión web (Windows PowerShell)

Con la exportación de Godot ya generada en `ARCANA/dist/web`, ejecutar desde PowerShell:

```powershell
Set-Location "$HOME\Desktop\Projects\arcana-play"
git switch main
git pull --ff-only origin main
Copy-Item ..\ARCANA\dist\web\* .\ -Recurse -Force
git status --short
git add -A
git commit -m "Actualizar versión web de ARCANA"
git push origin main
```

Comprobar que el árbol local está limpio antes de empezar y detenerse si falla algún paso. Revisar `git status --short` antes de añadir los cambios. Si no hay cambios, no hace falta crear un commit. La copia sobrescribe los archivos existentes, pero no elimina archivos obsoletos. No genera una nueva exportación de Godot.

GitHub Pages (si está habilitado): https://fernanpm95.github.io/arcana-play/
