# Nucleus

Landing page estática en español para Nucleus, una propuesta de servicio de pagos digitales. Presenta sus características, opciones de seguridad, comisiones y testimonios.

## Cómo visualizar

No hace falta instalar dependencias ni compilar el proyecto. Puedes abrir `index.html` directamente en un navegador o iniciar un servidor web local desde la raíz del proyecto:

```bash
python3 -m http.server 8000
```

Después, visita <http://localhost:8000>.

También puedes ver el proyecto en [Nucleus](https://jesusfuentesgalindo.github.io/nucleus/)

## Estructura

- `index.html`: contenido y estructura de la landing page.
- `src/css/index.css`: estilos que carga la página.
- `src/scss/`: archivos Sass fuente de los estilos.
- `src/img/`: logotipos, ilustraciones y otros recursos gráficos.
- `src/fonts/`: tipografía Montserrat.
- `LICENCE`: texto de la licencia GNU General Public License, versión 3.

## Desarrollo de estilos

La página utiliza directamente `src/css/index.css`. Los archivos Sass están en `src/scss/`; el repositorio no incluye una configuración de compilación o gestor de dependencias.

## Licencia

El proyecto está acompañado por la GNU General Public License versión 3. Consulta `LICENCE` para ver sus términos completos.