# Guía rápida de comandos Git

## 1. `git init`
Inicializa un nuevo repositorio Git en el directorio actual, creando la carpeta oculta `.git` para el control de versiones.

## 2. `git switch -c <rama>`
Crea una nueva rama y cambia a ella en un solo paso, permitiendo trabajar en una funcionalidad aislada.

## 3. `git status`
Muestra el estado del directorio de trabajo y del área de preparación: archivos modificados, nuevos o listos para commit.

## 4. `git commit -m "<mensaje>"`
Registra los cambios preparados en el historial del repositorio con un mensaje descriptivo.

## 5. `git push`
Envía los commits locales al repositorio remoto, actualizando la rama correspondiente en GitHub.

## Ejemplo práctico de flujo de trabajo

```bash
# 1) Inicializar el repositorio
git init

# 2) Crear y cambiar a una nueva rama de trabajo
git switch -c feat/mi-cambio

# 3) Revisar el estado de los archivos
git status

# 4) Preparar y registrar los cambios
git add .
git commit -m "feat: agregar mi cambio"

# 5) Enviar la rama al repositorio remoto
git push -u origin feat/mi-cambio
```
