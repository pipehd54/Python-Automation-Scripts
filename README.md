# Python Automation Scripts

Colección de scripts en Python enfocados en la automatización de tareas cotidianas: consumo de APIs, generación de reportes en Excel con gráficos, envío de correos electrónicos, manipulación de archivos/carpetas y organización automática de descargas.

## 📁 Estructura del Proyecto

```text
Python-Automation-Scripts/
├── api.py
├── automatizar_reportes.py
├── ejemplo_simple.py
├── enviar_email.py
├── modulos.py
├── mover-pdf.py
├── mover-words.py
├── ncr_ride_bookings.csv
├── Reporte.xlsx
├── 2025_2025_contactos_actualizados.csv
├── 2025_2025_productos.csv
├── 2025_2025_resultado.csv
└── 2025_2025_tiendas.csv
```

## 🐍 Descripción de los Scripts

### `api.py`
Script interactivo que consume la [PokéAPI](https://pokeapi.co/) usando la librería `requests`.
- Solicita al usuario el nombre de un Pokémon por consola.
- Realiza una petición `GET` a `https://pokeapi.co/api/v2/pokemon/{pokemon}`.
- Muestra en pantalla los **movimientos** y **tipos** del Pokémon consultado.
- Incluye comentarios de referencia rápida sobre los métodos HTTP (`GET`, `POST`, `PUT`, `DELETE`).

### `automatizar_reportes.py`
Automatiza la creación de un reporte en Excel a partir de un archivo CSV utilizando `pandas` y `openpyxl`.
- Lee los datos de `ncr_ride_bookings.csv`.
- Genera una tabla dinámica (*pivot table*) agrupando por `Payment Method` (filas), `Driver Ratings` (columnas) y sumando `Customer Rating` (valores redondeados).
- Exporta la tabla a `Reporte.xlsx` en la hoja `Reporte` a partir de la fila 5 (`startrow=4`).
- Agrega un gráfico de barras (`BarChart`) titulado **"Reporte de Calificaciones"** en la celda `B12` con estilo `5`.

### `ejemplo_simple.py`
Ejemplo básico de manejo del sistema de archivos con el módulo `os`.
- Verifica si la carpeta `NuevaCarpeta` existe en el directorio actual.
- Si no existe, la crea e informa por consola; si ya existe, muestra un aviso.

### `enviar_email.py`
Permite enviar correos electrónicos a través del servidor SMTP de Gmail con conexión segura SSL (`smtp.gmail.com:465`).
- Define la función `enviar_email(destinatario, asunto, cuerpo, remitente=None, password=None)`.
- Soporta obtener credenciales por parámetros, por variables de entorno (`EMAIL_REMITENTE` y `EMAIL_PASSWORD`) o solicitándolas de forma interactiva (ocultando la contraseña con `getpass`).
- En el bloque `if __name__ == "__main__":` incluye un ejemplo listo para configurar con un correo y contraseña de aplicación reales.

### `modulos.py`
Script de práctica y referencia sobre los módulos `os` y `pathlib` (`Path`, `PurePath`).
- Muestra la ruta del directorio de trabajo actual.
- Lista archivos y carpetas del directorio.
- Une rutas de forma multiplataforma.
- Crea carpetas simples y anidadas (`Carpeta_Python`, `Nueva_Python`, `NuevaCarpeta/Scripts`, `NuevaCarpeta1/Scripts`) usando `exist_ok=True` / `parents=True`.
- Contiene ejemplos comentados para renombrar carpetas y archivos masivamente (por ejemplo, anteponiendo `2025_` a archivos `.csv`).
- Consulta metadatos de `api.py`: ruta absoluta, nombre sin extensión (`stem`), extensión (`suffix`) y tamaño en bytes (`st_size`).

### `mover-pdf.py`
Organiza automáticamente los archivos PDF de la carpeta de Descargas (`~/Downloads`).
- Define la función `mover_archivos(origen, destino, extension='.pdf')`.
- Crea la carpeta destino `ArchivosPDF` dentro de Descargas si no existe.
- Busca todos los archivos que coincidan con `*.pdf`, los mueve usando `shutil.move` y muestra un resumen con la cantidad total de archivos movidos.

### `mover-words.py`
Funciona de manera equivalente a `mover-pdf.py`, pero orientado a documentos de Word (`.docx`).
- Define la función `mover_archivos(origen, destino, extension='.docx')`.
- Crea la carpeta destino `ArchivosWord` dentro de `~/Downloads` si no existe.
- Mueve todos los archivos `*.docx` hacia dicha carpeta e imprime el conteo final.

## 📊 Archivos de Datos y Salida

| Archivo | Descripción |
| :--- | :--- |
| `ncr_ride_bookings.csv` | Conjunto de datos de entrada (viajes/reservas) utilizado por `automatizar_reportes.py`. |
| `Reporte.xlsx` | Archivo Excel generado por `automatizar_reportes.py` con la tabla dinámica y el gráfico de barras. |
| `2025_2025_contactos_actualizados.csv` | Archivo CSV de datos de ejemplo/práctica de renombrado masivo de archivos (ver `modulos.py`). |
| `2025_2025_productos.csv` | Archivo CSV de datos de ejemplo/práctica de renombrado masivo de archivos (ver `modulos.py`). |
| `2025_2025_resultado.csv` | Archivo CSV de datos de ejemplo/práctica de renombrado masivo de archivos (ver `modulos.py`). |
| `2025_2025_tiendas.csv` | Archivo CSV de datos de ejemplo/práctica de renombrado masivo de archivos (ver `modulos.py`). |

## ⚙️ Requisitos e Instalación

La mayoría de los scripts utilizan únicamente la biblioteca estándar de Python (`os`, `shutil`, `pathlib`, `ssl`, `smtplib`, `email`, `getpass`). Para `api.py` y `automatizar_reportes.py` es necesario instalar dependencias externas:

```bash
pip install requests pandas openpyxl
```

## ▶️ Uso

Ejecuta cualquiera de los scripts directamente con Python desde la raíz del proyecto:

```bash
python api.py
python automatizar_reportes.py
python ejemplo_simple.py
python enviar_email.py
python modulos.py
python mover-pdf.py
python mover-words.py
```

> **Nota sobre `enviar_email.py`:** para usar Gmail con SMTP necesitarás una **contraseña de aplicación** y configurar las variables de entorno `EMAIL_REMITENTE` y `EMAIL_PASSWORD` (o editar los valores en el bloque `__main__`).
