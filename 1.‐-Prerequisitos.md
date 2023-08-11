<h2>Consola Web</h2>


<br> La consola web de Red Hat OpenShift proporciona una interfaz de usuario gráfica para realizar tareas administrativas, de gestión y de solución de problemas. Soporta las perspectivas **Administrator** y **Developer**.

**Home**
<br>En la página **Home** → **Overview**, se proporciona una visión general rápida del clúster, que incluye métricas de estado, conteos de recursos y una lista de eventos de transmisión, como actualizaciones de máquinas o errores de pods.

Puede navegar a la página **Home** → **Search** para buscar o crear recursos de cualquier tipo. La búsqueda también es un punto de partida útil para navegar por los recursos que no tienen navegación dedicada en el menú.

En la página **Home** → **Events**, se muestra una secuencia de eventos que se pueden filtrar y que se producen en el clúster y es un buen punto de partida para la solución de problemas.

**Operadores**
<br>Explore, instale y gestione operadores.

**Workloads, Networking y Storage**
<br>Gestione recursos comunes como implementaciones, servicios y volúmenes persistentes.

####REVISAR DE AQUI ABAJO

**Pipelines**
<br>Gestione opciones de configuración de compilación, compilaciones y flujos de imágenes.

**Observe**
<br>Vea alertas y realice consultas ad-hoc de Prometheus.

**Compute**
<br>Vea y gestione recursos de cómputo como nodos, máquinas y recursos de escalamiento automático de máquinas.

**Administración de usuarios**
<br>Vea y gestione usuarios, grupos, cuentas de servicio, roles y enlaces de roles.

**Administration**
<br>Vea y gestione diversos ajustes que son de interés para los administradores de clústeres, como actualizaciones de clústeres, operadores de clústeres, definiciones de recursos personalizados y cuotas de recursos.


**Acceso a la consola web de OpenShift**

La consola web de OpenShift ejecuta pods en la openshift-console. El operador de clúster de console en el proyecto openshift-console-operator gestiona la consola web. Puede descubrir la URL de la consola con el comando oc whoami.

```
[user@host ~]$ oc whoami --show-console
https://console-openshift-console.apps.cluster.example.com
```

<h2>Autenticación y autorización</h2>

**Proveedores de identidades**
<br>El servidor OAuth de OpenShift se puede configurar para que use muchos proveedores de identidades. A continuación, se presentan los proveedores de identidades más comunes:

**HTPasswd**
<br>Valida los nombres de usuario y las contraseñas con un secreto que almacena credenciales generadas mediante el comando htpasswd.

**Keystone**
<br>Permite la autenticación compartida con un servidor de OpenStack Keystone v3.

**LDAP**
<br>Configura el proveedor de identidades LDAP para validar los nombres de usuario y las contraseñas en un servidor de LDAPv3 mediante una autenticación de enlace simple.

**GitHub o GitHub Enterprise**
<br>Configura un proveedor de identidad GitHub para validar los nombres de usuario y las contraseñas contra GitHub o el servidor de autenticación GitHub Enterprise OAuth.

**OpenID Connect**
<br>Se integra con el proveedor de identidades OpenID Connect mediante un flujo de códigos de autorización.

<h3>Configuración de Identity Provider LDAP</h3>
<br> ##AGREGAR COMO CONFIGURAR LDAP Y LDAPS



<h3>Creación de usuarios y grupos</h3>

En la página User **Management** → **Users**, se muestran usuarios que han iniciado sesión previamente en OpenShift. OpenShift ofrece soporte para varios proveedores de identidades (IdP), incluidos HTPasswd, LDAP y OpenID Connect.

Al usar el proveedor de identidades HTPasswd, el editor de secrets puede simplificar la adición, actualización o eliminación de entradas en el secreto de HTPasswd. Después de usar un terminal para generar una entrada de HTPasswd nueva o actualizada, cambie a la consola web para modificar el secreto.

En la interfaz de usuario web, ubique el secreto en el proyecto openshift-config y haga clic en **Actions** → **Edit Secret**. La herramienta **Edit Key/Value Secret** gestiona la codificación base64. Agregue una línea para crear un usuario. Actualice una línea para cambiar la contraseña de un usuario. Elimine una línea para que un usuario no pueda iniciar sesión en OpenShift.

En la página User **Management** → **Groups**, se muestran los grupos existentes y puede crear grupos nuevos.


**Control de acceso basado en roles (RBAC)**
<br>El control de acceso basado en roles (RBAC) es una técnica para administrar el acceso a los recursos de un sistema de cómputo. En Red Hat OpenShift, RBAC determina si un usuario puede realizar determinadas acciones en el clúster o proyecto. Puede elegir entre dos tipos de roles según el nivel de responsabilidad del usuario: clúster y local.



