# Requerimientos de Servidores para la Aplicación

La implementación de esta aplicación requiere un servidor configurado con Docker y acceso a Internet. Este servidor deberá cumplir con los siguientes criterios técnicos y de infraestructura:

![image](https://github.com/user-attachments/assets/9c16ee17-9437-4158-850f-85afaded0a1a)


---

## **Puertos Requeridos**

1. **80/TCP**: Protocolo HTTP para el acceso web.
2. **443/TCP**: Protocolo HTTPS para acceso seguro en la web.
3. **10019/TCP**: Comunicación de la aplicación móvil.

---

## **Requerimientos de Hardware**

- **Memoria RAM**: 16 GB como mínimo; 32 GB recomendado para entornos de alta carga.
- **Almacenamiento**:
  - Servidor básico sin datos ni imágenes: 1–3 GB.
  - Para almacenamiento de datos e imágenes: 100 GB iniciales, con posibilidad de expansión futura.

---

## **Configuración del Servidor**

### **Servidor Básico (16 GB RAM)**

- **Uso**: Entornos de desarrollo o baja carga.
- **Capacidad**:
  - Espacio libre: 100 GB.
  - Rendimiento: Ideal para aplicaciones con pocos usuarios simultáneos.

![image](https://github.com/user-attachments/assets/02349935-e53c-4e6a-9d45-a0d478857b88)

### **Servidor Avanzado (32 GB RAM)**

- **Uso**: Entornos de producción o alta carga.
- **Capacidad**:
  - Espacio libre: 100 GB inicial, con expansibilidad.
  - Rendimiento: Optimizado para aplicaciones con alta concurrencia.

![image](https://github.com/user-attachments/assets/975aff1c-8e91-4782-8b3b-2209812c36d8)

---

## **Expansibilidad**

Se recomienda monitorear el uso de almacenamiento y planificar expansiones conforme a la cantidad de datos e imágenes generados.

- **Almacenamiento escalable**:
  - Soluciones basadas en sistemas de almacenamiento en red (NAS).
  - Integración con volúmenes en la nube.

---

**Nota:** Este documento presenta un enfoque general; las especificaciones exactas pueden variar según el uso de la aplicación y el crecimiento esperado.

