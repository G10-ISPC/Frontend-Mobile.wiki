
![DER RICCO_APP 2024 drawio](https://github.com/user-attachments/assets/f9f26390-e29d-4af7-a87d-53a32b1ee215)

Requerimientos:
1.	Registro de usuarios: Cada usuario puede registrarse con su email y contraseña.
2.	Login: Los usuarios pueden autenticarse mediante sus credenciales (email/contraseña).
3.	Perfil de usuario: Los usuarios pueden acceder y modificar su perfil.
4.	Modificación de datos: Los usuarios pueden cambiar su información personal (como dirección y teléfono).
5.	Baja del sistema: Los usuarios pueden darse de baja, eliminando su cuenta.
6.	Visualización de productos: Los usuarios pueden ver los productos (aunque no lo mencionas explícitamente, es lógico tener esta funcionalidad).
Tablas necesarias en tu modelo relacional:
1.	CustomUser (Usuarios): Gestiona la información de los usuarios.
2.	Direccion: Guarda las direcciones asociadas a los usuarios.
3.	auth_group (Grupos): Para gestionar roles y permisos si se necesita en el futuro.
4.	auth_permission: Para gestionar permisos específicos.
5.	auth_group_permissions: Relaciona permisos y grupos.
6.	authtoken_token: Para la autenticación mediante tokens.
7.	Producto: Para gestionar los productos disponibles en la tienda.
Relaciones Clave (Explicación):
•	CustomUser → Direccion: Un usuario puede tener una única dirección. Relación Uno a Uno.
•	CustomUser → authtoken_token: Un usuario tiene un token de autenticación para poder acceder a la aplicación. Relación Uno a Uno.
•	auth_group → auth_permission: Los grupos tienen permisos asignados, lo que permite gestionar los roles y accesos de los usuarios de manera más organizada.
Modelo Relacional Propuesto (DER)
1. CustomUser (Usuario)
•	PK: id
•	Atributos:
o	password
o	last_login
o	is_superuser
o	username
o	first_name
o	last_name
o	is_staff
o	is_active
o	date_joined
o	email
o	telefono
o	FK: direccion_id → Relaciona con Direccion.
Relaciones:
o	FK a Direccion: Relación uno a uno, cada usuario tiene una dirección.
o	FK a authtoken_token: Relación uno a uno, cada usuario tiene un token de autenticación.
2. Direccion
•	PK: id_direccion
•	Atributos:
o	calle
o	numero
Relaciones:
o	FK desde CustomUser: Relación uno a uno, cada usuario puede tener una dirección.
3. Producto
•	PK: id_producto
•	Atributos:
o	nombre_producto
o	descripcion
o	precio
4. auth_group
•	PK: id
•	Atributos: name
Relaciones:
o	FK a auth_permission (vía tabla intermedia auth_group_permissions): Relación muchos a muchos, cada grupo puede tener múltiples permisos y cada permiso puede pertenecer a varios grupos.
5. auth_permission
•	PK: id
•	Atributos:
o	name
o	content_type_id
o	codename
6. authtoken_token
•	PK: key
•	Atributos:
o	user_id (FK a CustomUser)
o	created
