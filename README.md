# PET-FY 🐾
¡Bienvenido a **PET-FY Web**! plataforma de adopción de mascotas, disponible en web, que conecta a refugios y clínicas veterinarias con potenciales adoptantes mediante una experiencia de descubrimiento inspirada en redes sociales.

# Repositorio GitHub con README
## 🛠️ Tecnologías Utilizadas

### 🌍 Frontend
- **Framework**: React + TypeScript
- **Bundler**: Vite
- **Estilos**: Tailwind CSS + Vanilla CSS (Ajustado con colores premium como `#ec4899`)
- **Gestión de Estado y Routing**: React Hooks + React Router DOM
- **Socket Client**: Socket.IO-client

## Cómo levantar el proyecto en local
1. Descomprime el archivo `.zip` y entra a la carpeta del proyecto:
   ```bash
   cd proyecto-final-integracion-ia-despliegue-nube-main
   ```
2. Instala las dependencias:
   ```bash
   npm install
   ```
3. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
4. Genera el build de producción (carpeta `dist/`):
   ```bash
   npm run build
   ```

## Despliegue en S3
- **Build command:** `npm ci && npm run build`
- **Output directory:** `dist`
- **YAML
   ![alt text](image-9.png)


## Enlace del frontend publicado en S3 (o evidencia equivalente)
- **Entrega el enlace del sitio. Si el laboratorio restringe el acceso público, entrega una evidencia equivalente: capturas del bucket con los archivos subidos, de la configuración de hosting estático y del sitio funcionando.
- **capturas del bucket con los archivos subidos
![alt text](image-6.png)
- **Configuración de hosting estático.
![alt text](image-7.png)
- **Sitio funcionado
http://proyecto-final-jhony-yaguana.s3-website-us-east-1.amazonaws.com/
![alt text](image-8.png)


## Captura de CI exitoso y artifact de build
- **Entrega una captura de la ejecución exitosa del workflow (en verde) y otra donde se vea el artifact de build generado.
![alt text](image-5.png)

## Captura del análisis de IA y de un caso de error controlado
- **Caso exitoso
   ![alt text](image-3.png)
- **Caso fallido
   ![alt text](image-4.png)

## Registro de un cambio entre dos versiones publicadas
- **Publica una primera versión de tu aplicación. Luego realiza un cambio, vuelve a compilar y publica una nueva versión.
   ![alt text](image.png)

- **Registra qué cambió entre ambas versiones, el commit de cada una y una captura del sitio antes y después del cambio.
   ![alt text](image-1.png)

- **Con este registro debes poder demostrar la trazabilidad commit → CI → build → publicación.
   ![alt text](image-2.png)