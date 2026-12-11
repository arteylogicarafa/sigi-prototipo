# SIGI · Maqueta con tour guiado

Maqueta navegable del **Sistema de Gestión de Inventario (SIGI)**, hecha solo con HTML, CSS y JavaScript, con un recorrido guiado paso a paso al estilo de Bootstrap Tour.

> **Es una maqueta, no un sistema funcional.** No tiene servidor ni base de datos, y los datos son ficticios. Nada se guarda. Sirve para mostrar el diseño de las pantallas y las reglas de validación de un sistema de información.

**Desarrollado por Rafa Guerrero.**

---

## ¿Qué incluye?

| Pantalla | Qué muestra |
|---|---|
| Inicio de sesión | Acceso como **Usuario** o **Administrador** y código de verificación (CAPTCHA) que debe coincidir |
| Crear cuenta | Formulario con validación de cada campo |
| Recuperar contraseña | Solicitud del enlace por correo, con validación del formato |
| Dashboard | Indicadores, productos por reponer y gráfico de movimientos |
| Registro de productos | Formulario validado y listado con acciones |
| Reportes | Filtros con fechas validadas, totales y botones de exportación (PDF, Excel, CSV, imprimir) |
| Bitácora | Registro de auditoría con filtros |
| Respaldos | Generar y listar respaldos |
| Restaurar | Tres pasos y confirmación escrita |

## Tour guiado

El botón **Iniciar tour guiado** (arriba a la derecha) abre un recorrido de 28 pasos. Cada paso resalta una zona de la pantalla y explica para qué sirve. El tour cambia solo de una pantalla a otra.

- Siguiente y Anterior con los botones o con las flechas del teclado.
- Esc o «Saltar tour» para cerrarlo.
- Está escrito a mano, sin librerías externas.

## Fichas técnicas

Los botones azules con una **«i»** abren ventanas emergentes con información de apoyo:

- Diagrama entidad-relación del modelo de datos.
- Consultas SQL del reporte y del panel.
- Tabla de la bitácora.
- Seguridad del acceso y matriz de roles.
- Cómo se hace un respaldo y cómo se restaura.

## Validaciones

Cada campo acepta solo lo que le corresponde, y si el dato es incorrecto muestra el formato esperado con un ejemplo.

- **Nombres y apellidos:** solo letras y espacios.
- **Cédula y teléfono:** solo números, con longitud y prefijos válidos.
- **Fechas:** formato `dd/mm/aaaa`, deben existir en el calendario. En el nacimiento se exige ser mayor de 18 años.
- **Correo:** formato válido.
- **Contraseña:** mínimo 8 caracteres con mayúscula, minúscula, número y símbolo, y confirmación igual.
- **Código del producto:** formato `PRD-0000`.
- **Nombre del producto:** solo letras.
- **Precio:** número con hasta 2 decimales.
- **Existencia mínima:** número entero.
- **CAPTCHA:** debe coincidir con el código mostrado.

## Cómo usarlo

1. Descargue o clone el repositorio.
2. Abra `index.html` con doble clic en cualquier navegador moderno (Chrome, Edge o Firefox).

No necesita instalar nada ni tener conexión a internet.

```bash
git clone https://github.com/<su-usuario>/<nombre-del-repositorio>.git
```

### Publicarlo en GitHub Pages (opcional)

1. En el repositorio, vaya a **Settings → Pages**.
2. En *Build and deployment*, elija **Deploy from a branch**.
3. Seleccione la rama `main` y la carpeta `/ (root)`, y guarde.
4. En unos minutos la maqueta quedará disponible en `https://<su-usuario>.github.io/<nombre-del-repositorio>/`.

## Estructura

```
.
├── index.html   # Toda la maqueta: estilos, pantallas y JavaScript en un solo archivo
└── README.md
```

## Tecnologías

- HTML5
- CSS3 (diseño adaptable, con pantallas desde 400 px de ancho)
- JavaScript (sin dependencias)

## Contexto académico

Este proyecto acompaña la *Guía metodológica para la planificación, diseño, desarrollo e implementación de un sistema de información*, elaborada para estudiantes de Informática, de la materia Programación.

## Licencia

Proyecto con fines educativos. Si desea que otras personas puedan reutilizarlo, agregue una licencia, por ejemplo MIT, desde **Add file → Create new file → LICENSE** en GitHub.

## Autor

**Rafa Guerrero**
