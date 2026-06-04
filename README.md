TaskMaster Pro
Una aplicación web de gestión de tareas (CRUD) moderna, rápida y eficiente, diseñada para ayudar a los usuarios a organizar sus pendientes diarios con una interfaz intuitiva y adaptable.

Tecnologías utilizadas
Frontend: React (Vite), JavaScript (ES6+), Tailwind CSS.

Persistencia: LocalStorage API (gestión de datos en el navegador).

Despliegue: Vercel.

Control de versiones: Git y GitHub.

Características principales
Operaciones CRUD: Crear, leer, actualizar y eliminar tareas de forma fluida.

Modo Oscuro/Claro: Interfaz personalizable que guarda la preferencia del usuario.

Persistencia de datos: Tus tareas se guardan automáticamente en tu navegador, por lo que no se pierden al recargar.

Diseño Responsive: Adaptado para funcionar perfectamente en dispositivos móviles y de escritorio.

Arquitectura del proyecto
El proyecto sigue una estructura de componentes modular en React:

App.jsx: Actúa como el controlador central y maneja el estado global de la aplicación.

TaskForm.jsx: Gestiona la entrada de datos del usuario.

TaskList.jsx / TaskItem.jsx: Se encargan de la renderización dinámica de la lista de tareas.
