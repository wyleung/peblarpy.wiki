Welcome to the peblarpy wiki!

The wiki will act as a knowledge base during development. After development this will be the reference for any implementations done, we will keep example payloads and edgecases documented here.

List of purpose and endpoints found:

| Category | endpoint | description | Example payloads |
| -------- | -------- | -------- | -------- |
| Authentication | /api/v1/auth/login | Perform login with password/token | [payload](payloads#auth-login) |
| Authentication | /api/v1/auth/status | Is client authenticated | [payload](payloads#auth_status) |
| Config | /api/v1/config/user | Configuration of the unit| [payload](payloads#config-user) |
| Diagnostics | /api/v1/system/diagnostics/snapshot | Live diagnostics |  [payload](payloads#system-diagnostics-snapshot) |
| Statistics | /api/v1/statistics/session | System session stats  | [payload](payloads#statistics-session) |
| System | /api/v1/system/info | System config overview  | [payload](payloads#system-info) |

