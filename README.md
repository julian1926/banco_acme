# Banco Acme - Sistema Bancario Web

## Descripción
Sistema bancario web completo desarrollado con HTML, CSS y JavaScript. Permite a los usuarios crear cuentas, iniciar sesión, realizar transacciones bancarias y gestionar sus finanzas de manera segura.

## Características Principales

### 🔐 Autenticación
- **Login seguro**: Sistema de autenticación con validación de credenciales
- **Creación de cuentas**: Registro de nuevos usuarios con validación de datos
- **Recuperación de contraseña**: Sistema para restablecer contraseñas olvidadas

### 💰 Operaciones Bancarias
- **Consignaciones**: Depósito de dinero a la cuenta
- **Retiros**: Extracción de dinero de la cuenta
- **Pago de servicios**: Pago de servicios públicos (energía, agua, gas, internet)
- **Consulta de saldo**: Visualización del saldo actual
- **Historial de transacciones**: Registro detallado de todas las operaciones

### 📊 Reportes y Documentos
- **Extracto bancario**: Generación de extractos por período
- **Certificado bancario**: Documento oficial de la cuenta
- **Impresión de comprobantes**: Funcionalidad para imprimir transacciones

### 🎨 Interfaz de Usuario
- **Diseño responsivo**: Adaptable a diferentes dispositivos
- **Menú lateral**: Navegación intuitiva con menú hamburguesa para móviles
- **Alertas interactivas**: Notificaciones con SweetAlert2
- **Tema oscuro**: Interfaz moderna con colores corporativos

## Estructura del Proyecto

```
BancoAcme-main/
├── index.html              # Página principal (Login)
├── assets/                 # Imágenes y recursos
├── Index/                  # Páginas del sistema
│   ├── CreateAccount.html  # Crear cuenta
│   ├── dashboard.html      # Panel principal
│   └── password.html       # Recuperar contraseña
├── JavaScript/             # Lógica de la aplicación
│   ├── script.js          # Login y autenticación
│   ├── CreateAccount.js   # Creación de cuentas
│   ├── dashboard.js       # Funcionalidades del dashboard
│   └── passwordd.js       # Recuperación de contraseña
└── Styles/                # Estilos CSS
    ├── styles.css         # Estilos generales
    └── dashboard.css      # Estilos del dashboard
```

## Cómo Usar

### 1. Acceso al Sistema
- Abre `index.html` en tu navegador
- Esta es la página principal con el formulario de login

### 2. Crear una Cuenta
- Haz clic en "Crear Cuenta" desde la página de login
- Completa todos los campos requeridos
- El sistema generará automáticamente un número de cuenta

### 3. Iniciar Sesión
- Selecciona el tipo de identificación
- Ingresa tu número de identificación y contraseña
- Accede al dashboard principal

### 4. Operaciones Bancarias
Desde el dashboard puedes:
- **Ver resumen de cuenta**: Saldo, información personal
- **Realizar consignaciones**: Depositar dinero
- **Hacer retiros**: Extraer dinero (hasta el saldo disponible)
- **Pagar servicios**: Servicios públicos
- **Consultar transacciones**: Historial de operaciones
- **Generar extractos**: Por período específico
- **Obtener certificados**: Documentos oficiales

### 5. Cerrar Sesión
- Usa la opción "Cerrar Sesión" en el menú lateral
- Serás redirigido al login

## Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **CSS3**: Estilos y diseño responsivo
- **JavaScript ES6+**: Lógica de la aplicación
- **LocalStorage**: Almacenamiento local de datos
- **SweetAlert2**: Alertas y notificaciones
- **Google Fonts**: Tipografía Roboto

## Almacenamiento de Datos

El sistema utiliza `localStorage` para almacenar:
- **Usuarios registrados**: Información de cuentas
- **Transacciones**: Historial de operaciones
- **Usuario activo**: Sesión actual

## Características de Seguridad

- **Validación de datos**: Verificación de información ingresada
- **Control de saldo**: Prevención de retiros mayores al saldo
- **Validación de contraseñas**: Confirmación en creación de cuentas
- **Sesiones**: Control de usuario activo

## Compatibilidad

- ✅ Chrome (recomendado)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Dispositivos móviles

## Instalación

1. Descarga o clona el proyecto
2. Abre `index.html` en tu navegador web
3. ¡Listo para usar!

## Notas Importantes

- Los datos se almacenan localmente en el navegador
- Al limpiar el caché del navegador se perderán los datos
- Para uso en producción, se recomienda implementar una base de datos real
- El sistema es completamente funcional sin necesidad de servidor

---

**Desarrollado para Banco Acme** 🏦





