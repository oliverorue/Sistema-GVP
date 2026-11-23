# Guion de Entrega — Sistema GVP

Este documento detalla el paso a paso para realizar la instalación y configuración inicial del sistema con un nuevo cliente.

---

## Antes de la visita

- [ ] Compilar el instalador: `scripts\build.bat`
- [ ] Llevar el `.exe` en un pendrive o tener link de descarga listo
- [ ] Confirmar horario con el cliente (1-2 h estimadas)
- [ ] Imprimir/llevar el acuerdo de mantenimiento para firmar

## Durante la instalación

1. Ejecutar `Sistema GVP Setup X.X.X.exe` como administrador
2. Seguir el asistente: Siguiente → Siguiente → Instalar → Finalizar
3. Abrir el sistema desde el acceso directo del escritorio
4. Esperar ~10 segundos a que arranque el servidor interno
5. Aparece la pantalla de **Activar Licencia**

## Activación

6. Pedir al cliente que lea el **MachineId** que aparece en pantalla
7. En tu PC (o laptop), ejecutar:
   ```
   node scripts/generate-license.js --company="Nombre Cliente" --machineId="ID" --expiresAt="2027-06-23"
   ```
8. Abrir `scripts/licence-Nombre_Cliente.txt`, copiar el base64
9. Enviar el base64 al WhatsApp del cliente (o copiarlo al pendrive)
10. El cliente lo pega en el textarea y presiona **Activar**
11. Verificar que muestra "Licencia activa" y permite continuar

## Configuración inicial

12. Iniciar sesión con `admin` / `admin123`
13. El sistema pide cambiar la contraseña → establecer una nueva y anotarla
14. Ir a **Configuración** y completar:
    - Nombre de la empresa
    - RUC
    - Dirección
    - Teléfono
    - IVA (10% para Paraguay)
    - Moneda (PYG)
    - Umbral de stock bajo
15. Crear **Categorías** junto con el cliente (ej: Fierros, Cemento, Pinturas, Sanitarios, Herramientas, Electricidad)
16. Cargar **5-10 productos de ejemplo** mientras el cliente mira
17. Asignar códigos de barrar si el cliente los usa

## Prueba funcional

18. Hacer una venta completa:
    - Buscar producto → Agregar al carrito → F5 (cobrar)
    - Seleccionar método de pago → Confirmar
    - Verificar que imprime el ticket
19. Mostrar el **historial de ventas**
20. Mostrar el menú **Reportes** (ventas del día, stock bajo)

## Backup

21. Ir a menú **Backup**
22. Crear un backup manual
23. Mostrar al cliente dónde se guarda
24. Recomendar guardar copias en pendrive periódicamente

## Cierre

25. Dejar anotado en un papel:
    - Usuario: admin
    - Contraseña: (la nueva)
    - Número de WhatsApp del desarrollador
    - Próximo pago de mantenimiento: [fecha]
26. Firmar el acuerdo de mantenimiento (2 copias, una para cada uno)
27. Preguntar si tiene dudas
28. Despedida y agradecimiento

---

## Recordatorio

- La DB está en `%APPDATA%/SistemaGVP/` — reinstalar NO borra datos
- El `license.dat` también está en `%APPDATA%` — reinstalar NO borra la licencia
- Si cambian de PC: copiar la DB y generar nueva licencia
