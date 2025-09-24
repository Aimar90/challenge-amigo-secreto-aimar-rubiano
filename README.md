# 🎁 Amigo Secreto - Sorteo Aleatorio

Una aplicación web interactiva para organizar sorteos de amigo secreto de manera fácil y divertida.

## 📋 Descripción

Esta aplicación permite a los usuarios crear una lista de amigos y realizar un sorteo aleatorio para determinar quién será el "amigo secreto". Es perfecta para organizar intercambios de regalos en familia, trabajo o entre amigos.

## ✨ Funcionalidades

- **Agregar nombres**: Añade nombres de amigos a la lista usando el campo de texto y el botón "Añadir"
- **Validación inteligente**: El sistema valida que no se ingresen nombres vacíos
- **Lista visual**: Todos los nombres agregados se muestran en tiempo real
- **Sorteo aleatorio**: Un clic en "Sortear amigo" selecciona aleatoriamente un participante
- **Interfaz amigable**: Diseño moderno y responsivo
- **Accesibilidad**: Soporte para navegación con teclado (Enter para agregar nombres)

## 🚀 Cómo usar

1. **Agregar participantes**:
   - Escribe el nombre de un amigo en el campo de texto
   - Haz clic en "Añadir" o presiona Enter
   - Repite el proceso para todos los participantes

2. **Realizar el sorteo**:
   - Una vez que tengas al menos un nombre en la lista
   - Haz clic en el botón "Sortear amigo"
   - ¡El resultado aparecerá en pantalla!

## 📁 Estructura del proyecto

```
challenge-amigo-secreto_esp-main/
├── index.html          # Estructura HTML principal
├── style.css           # Estilos y diseño visual
├── app.js              # Lógica JavaScript del sorteo
├── README.md           # Documentación del proyecto
└── assets/             # Recursos visuales
    ├── amigo-secreto.png
    └── play_circle_outline.png
```

## 🛠️ Tecnologías utilizadas

- **HTML5**: Estructura semántica y accesible
- **CSS3**: Diseño moderno con variables CSS y flexbox
- **JavaScript ES6+**: Lógica de funcionamiento y manipulación del DOM
- **Google Fonts**: Tipografías Inter y Merriweather

## 💻 Instalación y ejecución

1. Clona o descarga este repositorio
2. Abre el archivo `index.html` en tu navegador web preferido
3. ¡Comienza a agregar nombres y sortear!

No requiere instalación de dependencias ni servidor web.

## 🎨 Características del diseño

- **Colores**: Paleta azul y naranja con alta legibilidad
- **Responsive**: Se adapta a diferentes tamaños de pantalla
- **Accesibilidad**: Etiquetas ARIA y navegación por teclado
- **UX intuitiva**: Botones claramente identificados y retroalimentación visual

## 🔧 Personalización

Puedes personalizar la aplicación modificando:

- **Colores**: Cambia las variables CSS en `:root` del archivo `style.css`
- **Mensajes**: Edita los textos de alerta y resultados en `app.js`
- **Estilos**: Ajusta el diseño visual en `style.css`

## 📝 Funciones principales (JavaScript)

- `agregarAmigo()`: Añade un nombre a la lista con validación
- `mostrarAmigos()`: Actualiza la visualización de la lista
- `sortearAmigo()`: Realiza el sorteo aleatorio y muestra el resultado

## 🎯 Casos de uso

- Intercambios de regalos navideños
- Sorteos en fiestas de cumpleaños
- Asignación de tareas en equipos
- Juegos y dinámicas grupales
- Eventos corporativos

## 🤝 Contribuciones

Este proyecto es de código abierto. Si tienes ideas para mejorarlo:

1. Haz un fork del repositorio
2. Crea una rama para tu función
3. Realiza tus cambios
4. Envía un pull request

## 📄 Licencia

Este proyecto está disponible bajo la licencia MIT. Puedes usarlo, modificarlo y distribuirlo libremente.

---

¡Disfruta organizando tus sorteos de amigo secreto! 🎉
