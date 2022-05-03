url: /login

Corresponde al registro de usuarios en sitio y al inicio de sesión.

| variable | valor | 
| -------- | ----- | 
| `{{ login }}`|  `boolean` devuelve si el login esta habilitado en la configuración|
| **Usuario** ||
| `{ {user.id }}`| `number` id del usuario|
| `{{ user.name }}`| `string` nombre  |
| `{{ user.surname }`| `string` apellido  |
| `{{ user.email }}`| `string` correo electrónico |
| `{{ user.loged }}`|  `boolean` devuelve si el usuario está logueado |
| `{{ user.account_url }}`| `string` URL del perfil de usuario  |
| `{{ user.logout_url }}`| `string` URL de salida del usuario  |
| `{{ user.login_action }}` | `string` URL de inicio de sesión  |
