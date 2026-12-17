# NEXO | Sistema de gestión de alquileres

Aplicación web para gestionar inmuebles, usuarios y solicitudes de reserva. Proyecto académico grupal de la UNLP.

## Tecnologías y funcionalidades

- Python, Django, SQLite y Pillow.
- Catálogo de inmuebles con ficha y disponibilidad.
- Registro de inquilinos, inicio de sesión y solicitudes de reserva.

## Ejecutar localmente

1. Creá un entorno virtual: `python -m venv .venv`.
2. Activalo: `.venv\Scripts\Activate.ps1` en PowerShell o `source .venv/bin/activate` en macOS/Linux.
3. Instalá las dependencias: `python -m pip install -r requirements.txt`.
4. Creá la base local: `python manage.py migrate`.
5. Verificá la configuración: `python manage.py check`.
6. Levantá el servidor: `python manage.py runserver` y abrí http://127.0.0.1:8000/.

Para probar una reserva desde una base vacía, ejecutá `python manage.py createsuperuser` y cargá un inmueble ficticio desde `/admin/`. Luego cerrá esa sesión, registrá un inquilino ficticio en `/registro/` y solicitá una reserva desde el catálogo.

## Alcance y autoría

Esta copia de portfolio no incluye el historial del repositorio original, credenciales, la base existente ni archivos cargados por usuarios. La configuración es para una demo local, no para producción. El correo se imprime en la consola por defecto. Usá solo datos ficticios, especialmente en pantallas de pagos.

La autoría del código corresponde al equipo original. Esta copia no se presenta como un trabajo individual.
