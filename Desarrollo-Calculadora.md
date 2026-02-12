Calculadora TAP
Alumno: Sosa Xochimanca Pablo César  
Fecha: Febrero 2026 
Actividad 0 Primer apunte prueba de repositorio público



Descripción
Este proyecto consiste en el desarrollo de una interfaz gráfica para una calculadora funcional utilizando el lenguaje **Python** y el framework **Flet**. Esta aplicación permite realizar operaciones básicas (suma, resta, multiplicación y división) mediante una interfaz intuitiva, minimalista y manejo de eventos en tiempo real.



Configuración
Para el desarrollo de esta actividad, se realizaron los siguientes pasos técnicos:

1. Instalación de Python: Se descargó e instaló la versión 3.14 desde el sitio oficial.
2. Editor de Código: Se configuró **Visual Studio Code (VSC)** con las extensiones de Python para escribir el código.
3. Librería Flet: Se instaló el framework mediante la terminal con el comando:
  [text](url)

El proceso técnico comenzó con la instalación de Python, asegurando la activación de la casilla "Add Python to PATH" para su reconocimiento global, seguido de la instalación de Visual Studio Code y Git Bash desde sus sitios oficiales para habilitar el entorno de desarrollo y la terminal tipo Unix. La organización de archivos se realizó directamente en el escritorio de la computadora, donde utilicé la terminal para crear la jerarquía de carpetas necesaria mediante el comando mkdir, accediendo después a la ruta y abriendo el editor de código con el comando de apertura de VS Code. Los comandos ejecutados en Git Bash para este inicio fueron los siguientes:

```Bash

 mkdir -p ~/Desktop/TAP/calculadora
cd ~/Desktop/TAP/calculadora
code .```
Ya con el editor abierto, procedí a configurar el entorno virtual (venv) dentro de la carpeta calculadora para aislar las dependencias del proyecto y evitar conflictos con otras instalaciones, siguiendo estrictamente las recomendaciones oficiales de la documentación de Flet. Los comandos que ejecuté en la terminal para crear el entorno, activarlo e instalar la librería completa con todas sus dependencias fueron los siguientes:

```Bash

 python -m venv .venv
source .venv/Scripts/activate
pip install 'flet[all]'
flet --version```
Con el entorno virtual .venv activo y verificado, programé la aplicación en el archivo main.py. La interfaz se diseñó utilizando un componente ft.TextField como pantalla de resultados configurado en modo de solo lectura para garantizar que la interacción sea únicamente mediante los botones integrados. La arquitectura del código emplea una función principal que gestiona los eventos de clic a través de la propiedad data de los botones, permitiendo que una sola lógica centralizada procese números y operadores por igual. El código fuente completo implementado es el siguiente:

```Python
import flet as ft

def main(page: ft.Page):
    page.title = "Calculadora TAP"
    page.window_width = 280
    page.window_height = 450
    page.window_resizable = False
    page.padding = 15
    page.bgcolor = "#f0f0f0"

    # DISPLAY DE LA CALCULADORA, INICIALMENTE EN 0, CON UN FONDO GRIS CLARO Y ALINEADO A LA DERECHA
    display = ft.Text(
        value="0",
        size=28,
        weight=ft.FontWeight.BOLD
    )

    cont_display = ft.Container(
        content=display,
        bgcolor=ft.Colors.BLACK12,
        height=70,
        alignment=ft.Alignment(1, 0),  # derecha
        padding=10,
        border=ft.border.all(1, ft.Colors.GREY)
    )

    # LOGICA DE LOS BOTONES, RECIBE EL EVENTO Y REALIZA LA OPERACION CORRESPONDIENTE
    def boton_click(e):
        valor = e.control.data

        if valor == "C":
            display.value = "0"

        elif valor == "=":
            try:
                display.value = str(eval(display.value))
            except:
                display.value = "Error"

        else:
            if display.value == "0" or display.value == "Error":
                display.value = valor
            else:
                display.value += valor

        page.update()

    # ESTO CREA LOS BOTONES DE LA CALCULADORA, RECIBIENDO EL TEXTO Y COLOR COMO PARAMETROS
    def crear_boton(texto, color="blue"):
        return ft.Container(
            content=ft.Text(texto, size=20, color=ft.Colors.WHITE),
            bgcolor=color,
            expand=1,
            height=55,
            alignment=ft.Alignment(0, 0),
            border=ft.border.all(1, ft.Colors.WHITE),
            on_click=boton_click,
            data=texto
        )

    # BOTONES NUMERICOS IMPLEMENTADOS
    seccion_numeros = ft.Column(
        controls=[
            ft.Row([crear_boton("7"), crear_boton("8"), crear_boton("9")]),
            ft.Row([crear_boton("4"), crear_boton("5"), crear_boton("6")]),
            ft.Row([crear_boton("1"), crear_boton("2"), crear_boton("3")]),
            ft.Row([crear_boton("0"), crear_boton("C"), crear_boton("=")]),
        ],
        spacing=5
    )

    # REALIZACION DE OPERACIONES BASICAS, SUMA, RESTA, MULTIPLICACION Y DIVISION
    seccion_operaciones = ft.Row(
        controls=[
            crear_boton("+", "green"),
            crear_boton("-", "green"),
            crear_boton("*", "green"),
            crear_boton("/", "green"),
        ],
        spacing=5
    )

    # CONSTRUCCION FINAL DE LA CALCULADORA, AGREGANDO EL DISPLAY Y LOS BOTONES A LA PAGINA PRINCIPAL
    page.add(
        ft.Column(
            controls=[
                ft.Text("Numeros:", size=12),
                cont_display,
                ft.Divider(),
                ft.Text("Operaciones:", size=12),
                seccion_numeros,
                seccion_operaciones
            ],
            spacing=10
        )
    )

ft.app(target=main)```

En la implementación técnica, se cumplió con el requisito de habilitar el evento on_click para cada componente interactivo, utilizando la función integrada eval() de Python para procesar las cadenas matemáticas y un bloque de control de excepciones try-except para evitar el cierre inesperado de la aplicación en caso de errores aritméticos. 
En esta imagen se muestra la calculadora:
<img width="395" height="365" alt="image" src="https://github.com/user-attachments/assets/bfd153c1-6560-474c-9f19-52281bfbeafb" />
<img width="394" height="382" alt="image" src="https://github.com/user-attachments/assets/bbbc5c9b-ed03-4ea5-b552-dda42e6710ef" />

Finalmente, para compartir el proyecto de manera pública y realizar la entrega, utilicé Git Bash para inicializar el repositorio local, preparar los archivos evitando la subida del entorno virtual mediante un archivo .gitignore, y realizar la carga a GitHub mediante la siguiente secuencia de comandos que vinculan el trabajo local con el servidor remoto:

```Bash
 git config --global user.email "tu_correo@ejemplo.com"
git config --global user.name "SosaXPabloC"
git init
git add .
git commit -m "Entrega completa: Materiales, Carpetas, Flet y Lógica"
git branch -M main
git remote add origin https://github.com/SosaXPabloC/calculadora-flet.git
git push -u origin main``` 