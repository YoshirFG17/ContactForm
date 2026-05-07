# Formulario de Contacto Web

## Información Institucional
**Instituto:** IESTP Carhuaz  
**Ubicación:** Centro Poblado de Toma, Carhuaz - Ancash - Perú  

---

## Descripción del Proyecto
Este proyecto consiste en la creación de una página web de contacto utilizando HTML y CSS.  
La página tiene como finalidad permitir que los usuarios puedan enviar información y comunicarse mediante un formulario web.

El diseño utiliza diferentes controles de formulario para mejorar la organización y facilitar el ingreso de datos.

---

## Resumen de la Página

La página contiene:

- Campo oculto (`hidden`).
- Campo para ingresar nombre.
- Campo para correo electrónico.
- Área de texto con asuntos predeterminados.
- Sección de checkboxes para indicar cómo conoció la página.
- Campo para escribir mensajes.
- Checkbox para aceptar políticas de privacidad.
- Enlace hacia una página de política de privacidad.
- Marca o firma del autor.

---

## Elementos HTML Utilizados

| Etiqueta | Función |
|----------|----------|
| `div` | Organización del contenido |
| `h2` | Subtítulos del formulario |
| `input` | Entrada de datos |
| `textarea` | Área de texto |
| `checkbox` | Opciones seleccionables |
| `label` | Descripción de campos |
| `a` | Enlace a otra página |
| `br` | Saltos de línea |

---

## Funcionalidades

### Ingreso de Datos
El usuario puede escribir:

- Nombre
- Correo electrónico
- Mensaje personalizado

---

### Selección de Asunto
Se utiliza un `textarea` en modo lectura para mostrar opciones como:

- Pedir presupuesto web
- Solicitar cita previa
- Otros

---

### Opciones de Conocimiento
El usuario puede seleccionar cómo conoció la página:

- Un amigo
- Googleando
- Buzoneo
- Otro

---

### Políticas de Privacidad
El formulario incluye un checkbox para aceptar el aviso legal y la política de privacidad antes de enviar información.

---

## Código Principal

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="CSS/style.css">
    <title>Login 2</title>
</head>
<body>

<div class="conteiner">

    <input type="hidden" name="Campo_oculto"><br>

    <h2>Nombre:</h2>

    <div class="caja">
        <input type="text" placeholder="Escribe tu nombre">

        <h2>Email</h2>

        <input type="email" placeholder="correo@empresa.com">
    </div>

    <h2>Asunto</h2>

    <textarea readonly>
        Pedir presupuesto web
        Solicitar cita previa
        Otros 
    </textarea><br>

    <h2>¿Como nos has conocido?</h2>

    <div class="check">

        <input type="checkbox" name="friend">
        <label>Un amigo</label>

        <input type="checkbox" name="Google">
        <label>Googleando</label>

        <input type="checkbox" name="buzeneo">
        <label>Buzoneo</label>

        <input type="checkbox" name="other">
        <label>Otro</label><br>

    </div>

    <h2>Escribe tu mensaje</h2>

    <div class="mensaje">
        <input type="text"><br>
    </div>

    <div class="politic">

        <input type="checkbox" name="politicas">

        <label>
            He leído y acepto el aviso legal y la política de privacidad
        </label>

    </div>

    <div class="marca">
        <label>@Yoshiro</label>
    </div>

</div>

</body>
</html>
```

---

## Objetivo del Proyecto
Aprender el uso de formularios HTML aplicando distintos tipos de entradas, áreas de texto, checkboxes y enlaces para crear una página web de contacto funcional y organizada.

---

## Autor
Estudiante del IESTP Carhuaz  
Centro Poblado de Toma - Carhuaz - Ancash - Perú