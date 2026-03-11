# Flask en Docker - Proyecto de ejemplo

Este proyecto es un ejemplo de cómo ejecutar una aplicación Flask dentro de un contenedor Docker.

---

## 1. Crear el entorno virtual (opcional)

```bash
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# En Windows PowerShell: venv\Scripts\Activate.ps1
# En Windows CMD: venv\Scripts\activate.bat
```
## 2. Instalar dependencias

Crea un archivo requirements.txt con las siguientes líneas:
```bash
flask
```
Instala las dependencias:
```bash
pip install -r requirements.txt
```
## 3. Construir la imagen Docker
```bash
docker build -t pepe/imagenpython:1.0 .
```
## 4. Ejecutar el contenedor
a) Modo interactivo (bloquea la terminal):
```bash
docker run -p 5000:5000 pepe/imagenpython:1.0
```
b) Modo detach (segundo plano):
```bash
docker run -d -p 5000:5000 --name flaskapp pepe/imagenpython:1.0
```
c) Ver contenedores corriendo:
```bash
docker ps
```
d) Detener contenedor:
```bash
docker stop flaskapp
```
## 5. Acceder a la aplicación
Abre tu navegador en:
```bash
http://localhost:5000
```

