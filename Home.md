# Instalación localización Argentina 

Escenario Empresa simple, responsable inscripto 

Previo a crear la base de datos actualizar los addons y localización en el servidor.

-----------------------------------------------------------------------

1 Configurar la zona horaria 

2 Activar Características Técnicas

Ingresar a Configuración / Usuarios 

- Editar Administrador - Marcar características técnicas - guardar - presionar F5 

3 Instalar el módulo Localización Argentina

Ingrese a Configuración / Módulos Locales

- Instale el módulo Argentinian localization / l10n_ar_base 

4 Instalar los módulos de facturación Argentina y de manejo de otros documentos + Plan de cuentas contables genéricas 

Ingrese a Configuración / Configuración / Localización Argentina

- Marcar el módulo - Argentinian invoicing and other documents Management  - presionar aplicar

- Esperar a que el wizard nos presente el pop up  “Configurar datos de contabilidad”

- Seleccionar Paquete contable - Argentina - Plan Contable General presionar el botón continuar

- Esperar a que el wizard nos presente el pop up “Establezca las opciones de su contabilidad” 

Seleccionar Plantillas del plan de cuenta - Plan Contable Genérico de Argentina para Responsables Inscriptos

Seleccione - Moneda - ARS presione el botón aplicar 


5 Instalar el módulo Contabilidad y finanzas

Ingresar a Configuración / Configuración / Localización Argentina

- Marcar el módulo - Manage Financial and Analytic Accounting. - presione aplicar.

6 Instalar los módulos de títulos y referencias usados frecuentemente + Bancos + Provincias Argentinas  

Ingresar a Configuración / Configuración / Localización Argentina

- Marcar los módulos - Título y referencia del partner utilizado usualmente en Argentina - Provincias Argentinas - Bancos de Argentina - presione aplicar.

7 Configurar datos básicos de su compañía

Ingresar a Configuración / Compañías / Compañías

Seleccionar - Your company 

Escribir el nombre de su empresa en el campo nombre de la compañía.
Presionar el botón editar - en el campo Responsability seleccione IVA Responsable Inscripto, luego en el campo Start-up Date colocar la fecha de inicio de actividades de la empresa. Presione el botón Guardar.

8 Crear y configurar el diario de Ventas de su compañía

Ingresar a Configuración / Compañías / Compañías

Seleccionar - Your company 

Abrir solapa Diarios - Presionar el botón crear - En el campo tipo seleccione Venta - En el campo Cuenta de débito predeterminada ingrese 1.1.02.00.010 Deudores por ventas - En el campo Cuenta de Haber predeterminada se ingresa 4.1.01.00.010 Venta de mercadería -  En el campo Punto de Venta ingrese el número de punto de venta necesario Ej.: 1 y nos pide crear el punto presionamos en el botón crear - En el siguiente pop up seleccione en el campo tipo manual y en el campo número ingrese 1 - Presionamos el botón guardar* Presionamos el botón confirmar.
* Este punto admite varias configuraciones distintas se probó y documento la primera.

9  Crear y configurar el diario de Compras de su compañía 

Ingrese a Configuración / Compañías / Compañías

Seleccione - Your company 

Abrir solapa Diarios - Presione el botón crear - En el campo tipo seleccione Compra - En el campo Cuenta de débito predeterminada ingrese 1.1.05.00.010 Mercadería - En el campo Cuenta de Haber predeterminada ingrese 2.1.03.01.010 Proveedores - Presione el botón confirmar.

10  Crear y configurar el diario de Caja - efectivo de su compañía

Ingrese a Configuración / Compañías / Compañías

Seleccionar - Your company

Abrir solapa Diarios - Presione el botón crear - En el campo tipo seleccione Efectivo  - Presione el botón confirmar.

11  Crear y configurar el diario de Banco de su compañía

Ingrese a Configuración / Compañías / Compañías

Seleccione - Your company

Abrir solapa Diarios - Presione el botón crear - En el campo tipo seleccione Banco - En el campo Sufijo del Nombre ingrese el nombre de su banco por ejemplo - Presione el botón confirmar.


12  Instalar y configurar AEROO REPORTS (esto le permitirá usar reportes argentinos)

Ingrese a Configuración / Configuración / Localización Argentina

- Marcar el módulo - Add Account VAT Ledger models and report. Presione el botón Aplicar

Esperar a que el wizard nos presente el pop up Aeroo Reports Installation - Presione el botón Continue - 

Esperar a que el wizard nos presente el pop up Aeroo DOCS connection - Marcar el campo enabled - seleccione en el campo Authentication simple Authentication - Presione El botón Apply and test - 

Esperar a que el wizard nos presente el pop up Configure DOCS connection, si todo es correcto deberíamos ver el siguiente mensaje

Success! Connection to the DOCS service was successfully established and PDF convertion is working. 

Presione el botón Finish

NOTA : de momento al terminar el paso anterior le saca fuera de su odoo, presione el botón retroceder de su navegador para volver a odoo.

13 Instalar los reportes para facturas de venta y el módulo de ventas

Ingrese a Configuración / Configuración / Localización Argentina

- Marcar el módulo - Argentinian Aeroo Like Invoice Report - presione el botón aplicar

14 Instalar los reportes para remitos 

Ingrese a Configuración / Configuración / Localización Argentina

- Marcar el módulo - Argentinian Aeroo Like Remit Report - presione el botón aplicar

15 Instalar los reportes de compras y el módulo de compras

Ingrese a Configuración / Configuración / Localización Argentina

- Marcar el módulo - Argentinian Aeroo Like Purchase Reports - presione el botón aplicar

16 Instalar los reportes de ventas

Ingrese a Configuración / Configuración / Localización Argentina

- Marcar el módulo - Argentinian Aeroo Like Sale Reports - presione el botón aplicar

17 


