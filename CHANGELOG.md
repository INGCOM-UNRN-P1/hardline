# Changelog

## [2027-A.0] - 2026-12-02

### Agregado

- **hardboiled**: implementar modulo Android de sensores y emparejamiento (`5a8cf52`)
- **cyberdeck**: commit inicial de especificaciones y companion Android (`3c8e2bf`)

### Cambiado

- renombrar proyecto a hardline y reparar paquetes SDK en CI (`ceb1082`)

### Documentación

- **readme**: actualizar información de contacto (`2da80d4`)

### Mantenimiento

- **workflows**: actualizar actions a versiones con Node.js 24 (`d38f529`)
- **git**: untrack __pycache__ artifacts and update .gitignore (`f0e9e67`)
- agrega smoke test de especificaciones (`537877d`)

## [Unreleased]

- Ola 40: primera APK Android (API 26+) con Compose y módulo hardboiled.
- Emparejamiento mDNS/QR/manual, PIN obligatorio y token de reconexión WebSocket.
- Acelerómetro a ADC 0/1/2 con Vref negociada y muestreo 20–60 Hz; botones
  hápticos y sacudida a IRQ según capacidades de la placa.
- Wrapper Gradle, tests JVM y CI para compilar, revisar y entregar el APK.
