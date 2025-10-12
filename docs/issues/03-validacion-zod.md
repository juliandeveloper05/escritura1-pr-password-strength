# Issue: Integrar validación con Zod en `registerSchema`

**Descripción**  
Aplicar reglas de contraseña al esquema de registro y mostrar errores claros.

**Responsable:** Integrante C

**Riesgos**  
- Conflicto con validaciones existentes.  
- Mensajes de error ambiguos.

**Criterios de aceptación**  
- Rechaza contraseñas que no cumplan reglas.  
- Mensajes localizados y útiles.

**Checklist**  
- [ ] Esquema Zod actualizado  
- [ ] Mensajes de error i18n  
- [ ] Bloqueo de submit si fortaleza < media
