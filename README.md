# Checklist Técnico de IA y Anonimización para Clínicas Dentales

Guía técnica y checklist operativo en abierto para equipos de recepción, administración y dirección de clínicas dentales que desean utilizar **Claude** u otras herramientas de IA generativa minimizando riesgos técnicos de exposición de datos personales.

> Mantenido por [OnlineExpansions](https://onlineexpansions.com/) — [IA para Clínicas Dentales](https://onlineexpansions.com/ia-para-clinicas-dentales/) y [Hub de Guías y Recursos](https://onlineexpansions.com/ia-para-clinicas-dentales/recursos/).

---

## Descargo de Responsabilidad Técnica y Normativa

Este repositorio recoge **buenas prácticas estrictamente técnicas y operativas** (anonimización previa, control de cuentas, desactivación de entrenamiento y separación de entornos). **No constituye asesoramiento jurídico ni sanitario.** La adecuación legal definitiva al RGPD (Art. 9) y la LOPDGDD debe validarse siempre con el Delegado de Protección de Datos (DPD) o asesoría jurídica de cada clínica.

---

## Checklist Técnico Previo al Uso de IA en Clínica

### 1. Configuración de Cuenta y Privacidad
- [ ] Utilizar planes profesionales/API con política explícita de **no entrenamiento con datos del cliente** (nunca cuentas personales gratuitas sin control).
- [ ] Activar autenticación en dos factores (2FA) y cuentas nominales por puesto (nunca una sola contraseña compartida sin trazabilidad).
- [ ] Revisar región de procesamiento y anexos de tratamiento de datos (DPA) ofrecidos por el proveedor.

### 2. Regla de Anonimización Antes de Cualquier Prompt
- [ ] **Nunca introducir** nombre completo, apellidos, DNI/NIE, teléfono, dirección, número de historia clínica ni radiografías con metadatos identificativos.
- [ ] Sustituir identificadores reales por códigos neutros (ej. `Paciente_Caso_01`) para redactar explicaciones de tratamientos, mensajes de seguimiento o borradores administrativos.
- [ ] Eliminar metadatos EXIF/PDF antes de subir cualquier documento auxiliar.

### 3. Separación de Flujos Administrativos vs. Clínicos
- [ ] Limitar la IA en recepción a tareas no diagnósticas: explicación clara de presupuestos, recordatorios de citas, recuperación de huecos de agenda y preguntas frecuentes de horarios/ubicación.
- [ ] Mantener siempre revisión humana obligatoria (*Human-in-the-Loop*) antes de enviar cualquier comunicación sensible al paciente.

---

## Recursos Relacionados

- [Capacitación e Implantación de IA para Clínicas Dentales](https://onlineexpansions.com/ia-para-clinicas-dentales/)
- [Hub de Guías de IA para Clínicas Dentales](https://onlineexpansions.com/ia-para-clinicas-dentales/recursos/)

## Licencia

GPLv3 — Autor: Santiago Galán ([onlineexpansions.com](https://onlineexpansions.com)).
