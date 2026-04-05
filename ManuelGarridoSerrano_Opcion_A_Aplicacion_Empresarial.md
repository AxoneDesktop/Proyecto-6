# Sistema de Gestión Inteligente de Inventario mediante IA
## Opción A – Aplicación empresarial de Inteligencia Artificial

**Autor:** Manuel Garrido Serrano  
**Proyecto:** Proyecto 6 – Técnicas de IA y una aplicación empresarial  
**Empresa:** Tienda de alimentación (propuesta desarrollada en "Redefiniendo los procesos de una empresa")  
**Funcionalidad elegida:** Gestión predictiva de inventario con compras automáticas

---

## 1. Contexto y Necesidad Real

En una tienda de alimentación, la gestión del inventario es uno de los procesos más críticos y costosos. Los principales problemas que sufren este tipo de negocios son:

- **Roturas de stock**: el producto no está disponible cuando el cliente lo necesita → pérdida de ventas y de confianza
- **Exceso de stock de productos perecederos**: genera mermas, pérdida económica directa y problemas de espacio
- **Pedidos reactivos**: el encargado decide cuándo pedir basándose en intuición o revisiones visuales, sin datos objetivos
- **Falta de anticipación a picos de demanda**: festivos, cambios de temporada o tendencias de mercado no se incorporan al reaprovisionamiento

La IA permite transformar este proceso de reactivo a **proactivo y automatizado**, reduciendo costes operativos y mejorando la disponibilidad de producto.

---

## 2. Funcionamiento del Sistema

El sistema sigue un ciclo continuo de datos → predicción → optimización → acción, tal y como se representa en el diagrama adjunto.

### 2.1 Fuentes de datos (entrada)

| Fuente | Datos que aporta | Tecnología |
|---|---|---|
| **TPV / ERP Odoo** | Historial de ventas por producto, hora y día | API REST de Odoo |
| **Sensores IoT (RFID + básculas)** | Nivel de stock en tiempo real por SKU | Lectores RFID + MQTT |
| **Google Trends API** | Tendencias de búsqueda de productos del sector | Google Trends API |
| **Calendario (festivos y temporadas)** | Variables contextuales (Navidad, verano, etc.) | API pública de festivos |

### 2.2 Pipeline de datos

Todos los datos anteriores se integran en un **pipeline unificado** usando:
- **Apache Kafka**: recoge eventos en streaming desde TPV y sensores en tiempo real
- **dbt (data build tool)**: limpia, transforma y normaliza los datos
- Resultado: un **feature store** con todas las variables de entrada listas para los modelos

### 2.3 Modelo Predictivo de Demanda

Se usa un **ensemble de dos modelos** complementarios:

| Modelo | Función | Por qué se elige |
|---|---|---|
| **Facebook Prophet** | Captura estacionalidad semanal, mensual y festivos | Diseñado para series temporales con patrones periódicos, robusto ante datos faltantes |
| **XGBoost** | Incorpora variables externas (tendencias Google, precio, clima) | Permite añadir features adicionales que Prophet no gestiona bien |

- **Horizonte de predicción:** 4 semanas por producto y tienda
- **Reentrenamiento:** semanal con nuevos datos de ventas
- **Gestión del ciclo de vida:** MLflow (registro de versiones, métricas y despliegue)

### 2.4 Optimizador de Stock

Las predicciones de demanda alimentan a un **optimizador** basado en **Google OR-Tools** (programación lineal entera mixta) que calcula para cada SKU:

- **Punto de pedido (ROP)**: nivel de stock a partir del cual hay que lanzar una orden
- **Cantidad óptima de pedido (EOQ)**: minimiza el coste total (almacenaje + gestión de pedido + coste de rotura)
- **Selección de proveedor**: elige el proveedor con mejor combinación de precio, plazo y fiabilidad

### 2.5 Decisión y Acción Automática

El sistema evalúa en cada ciclo (cada 6 horas) si el **stock actual < punto de pedido**:

**Ruta SÍ → Generación automática de orden de compra:**
1. OR-Tools genera la orden con cantidad y proveedor óptimos
2. La orden se envía al **ERP Odoo** que la tramita vía **EDI o API REST** al proveedor
3. El **Dashboard Power BI** notifica al gerente con el detalle de la orden y la previsión de llegada

**Ruta NO → Monitoreo continuo:**
- El sistema continúa monitorizando el stock con **Grafana**
- Envía alertas proactivas vía **Slack** si se detecta una tendencia de bajada acelerada
- A las 6 horas reinicia el ciclo de evaluación

---

## 3. Tecnologías utilizadas (resumen)

| Capa | Tecnología concreta | Función |
|---|---|---|
| Ingesta de datos | Apache Kafka | Streaming en tiempo real |
| Transformación | dbt | Limpieza y normalización |
| Predicción | Facebook Prophet + XGBoost | Demanda futura por SKU |
| Gestión modelos | MLflow | Versionado y reentrenamiento |
| Optimización | Google OR-Tools | Cálculo EOQ y ROP |
| Integración ERP | Odoo + EDI/API REST | Gestión de órdenes y proveedores |
| Visualización | Power BI | Dashboard del gerente |
| Monitoreo | Grafana + Slack | Alertas operativas |
| Infraestructura | Cloud (AWS / Azure) | Alojamiento de pipelines y modelos |

---

## 4. Beneficios esperados

- **Reducción de roturas de stock** estimada en un 60-70% gracias a la anticipación de 4 semanas
- **Reducción de mermas** en productos perecederos al ajustar mejor las cantidades pedidas
- **Ahorro de tiempo operativo**: el encargado deja de realizar revisiones manuales diarias
- **Mejora de la experiencia del cliente**: producto disponible cuando y donde se necesita

---

## 5. Diagrama de arquitectura

El diagrama completo del sistema está disponible en draw.io:

> **URL pública del diagrama:** [Ver diagrama en draw.io](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=diagrama_opcion_a.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20id%3D%22mQhK8Z4Y0--3PRWrYJ95%22%20name%3D%22Sistema%20IA%20-%20Gesti%C3%B3n%20de%20Inventario%22%3E3Vtbd9o%2BEv80Pv%2F2oT2%2BYz86YFJOGswCyab7skfYArQ1Fkc2hOTT70i%2BYIJDHWIgTR6IPR5J1sxvrgJJay821wwt57c0wKGkysFG0jqSqmqGZcA%2FTnlKKYphpYQZI0FKkreEEXnGGV9OXZEAxxktJSWUhglZ7hJ9GkXYT3ZoiDH6uMs2pWGwQ1iiGd55DU4Y%2BSjEe2z%2FJkEyz6i2XGL%2Fgclsni%2Bt5k8WKOfOCPEcBfSxRNJcSWszSpP0arFp45BLb1cw3VeeFm%2FGcJTUGTC%2BDuyHxVB%2BWN79%2BC9ZG%2Fiu431rmfvTZDPHyVMuhQRv4NnVPFmEQFDgMk4Y%2FY3bNKRMsGgK1pAxhSdTEoZVdBSSWQQ0H9bB8PBqjVlCQNJO9mBBgoAvePU4JwkeLZHPV38EXAGN0VUU4CBbfUqjpLTGVPxl9AxDCudLN7JG4SrbiKSaId%2FJpLS%2Ff%2Fiob7EY5ij6cvMPcM0416g3Gru3DvB2XPi4dkfjntTWJFvrw22vP3Z%2F9q5d%2BJdz9Pr3cOsMe16%2BEKhjkk9XLM5yirf0CZ%2FwSotgNF9IclXJkmEFfr8MQT5lDrxYMhwjRpCwMsyXFKPaqnTVgosxwVGA8mcg2QVIuzyFkAcIHm9Kus7wco3pAifsCVjmJUgbmQk%2FbvHfykGezfJNsW37uyzLCoCwJWuKmo3JrN62tO%2FAYWuWbeqWrmU%2BAGXGOSsW3sIXLjIEvwXNrYbQbPoWnlSgOUDYmvpvQrPAZLa4UoHRXWTvI7YLaOhyQDgG17Qqd%2B845EY55jrO2BsdpVj1%2FYpVZONMmrXqaHZXllV%2BpKT011R7AAxb1dmHVH7I7aSGPx7cC2V24dMdDuDTCyit5zTuuUnHXJckTlLDZvAa8T7nlwAllHNi2NPKT1YMIlD89SiwmPtgUXLPsAWLdRgslnEesNifCiwjHMUU%2FD739nRcDyTDbq8jEAbP5AlHiaPE%2FiqshEmcUP83hwmPMQmBKANQlBlG4QmxYin6R8CKJX8qrFxTOgt57B%2FDdgIOGWfQqweZMQzAkU%2BEbxH5wwIzHzzGIceygegXndSnmNqH8ClWRb79F%2BOkDRUOZIqM1Aw6XQghZC10zrWYcB8B0aTSnUAtxlMsuuU7pR%2FRzY%2FhR9ST48PAVqBX4cNSJ5ppvsgt5fcBhBcitiPZtuR2pStLsrpp9jnoDaDq6RclT5Z%2B1sGQAzudc79yg6a%2FeZECgQeCzIJEs9eCTxbAgknC2ROGonhK2WKnKOKogUJnSfAz%2Brq%2FqqioTMnmG77GEWZ85VUk5k55Sc46xQhyJCxURvn%2FYldkuysYS6Yk9Yu87cDfmgpDkEV0BalCfTYJceFGAQ%2FcVI4ygZa8ZwLmfo6uH3SRqnKeHN3STm0C0yk2%2FUoXGZgT02jaBNLSy9El20zBf%2Bt13J8et4Kh2%2Bm1x717r7AD99bpd5x6lrC3lBvFeDHh7%2FXKDHIXRDShlKdpA0aXcywsArwy2AKNoBwNUJAZwzTz1Vv7ebi%2BojQWI8roTKM3iv9gNQOGA%2BJjAecFSvsL4NX5J6MB1BW0qGUCkWl2UEGI%2BQhxm7coflBGnnmEEHuV9YIpLnMNMbcaHIF3gAtaMHEQfrn9OQ3p43ExxWrAoDRdOY9B6Z%2FSoGxdclqpQXmDce%2B29x%2Bn4w1zQxqNvfZNPTMqkl1v%2BG1MacgR9AUwOWNoN0SEJMICOqJb86coAbkRr5S44Fcp9oQbX4IVCKf%2FxfX%2B9TWzNR9FSWZ66XLLhCy2BjK6ueN5NInIgjyD6aQxI062wQGF8KqA8%2F%2FhbEZGeZ1%2BsWCht%2BzzYNuohe05XUxW8RG4nqpvxHUN%2BHLn1B1lxTLykxXHVIVvRwv%2BdhmA5UEFiLRuNcKPcWj7SbK6p%2FTWYaWbsnUepdc6bXiPQ8MKpMmtKsXbZktDLxT%2FziKq1JvNEoRrt%2B8OnXbplED4NG%2FYcYubtnc7GNZMFNpb9%2FKUxts1xoFwLTEOsS9if0ArqjC0Sugi7fvw7fFzAFy4JXFIR7mrAq8kpmvG26j6XkfwcPu4ZZ4pNa11MPC3AQ9qMift8uVN5I5X9%2BSJBaLgwtGaiNpEFvGxBLCXI9bb1A5y3yLBE%2B0leeiOxk2V%2BG8GkS2fCUQnP4OYWj6uDlsTy9AN%2BUTey3JSEHWc0Y8rzxlyTA3oI%2Bau4qpm99AJ4U1EDr9fyOfommGWuqGXg28GvTgtByKyxsXZZtaXbgtg8hqklNO1BVMM6H3f6WYDAFRl7Uzh8%2FTnGm%2FqMTUEQEWylBddpluv3xt7Q9cT8bI%2F7vXvajq2PD3zbqTtabougLgmcakm8FO3Z84r6gqGplnVKspnVGC75ARHIeILNRQ4lZeQM3T1IwROu9bxyJ9O1CMa4Rdgy0mvn45zdOXH7CGeJrUw9dP95b7ahjlCV%2Bq%2BrqyXyfUfVGWd6csP9gc7obCqFNZd8QhQVL%2FZOVIzilG0N2rGPlPZY3%2Bws4FKzQzIEvM%2BSZHZ3dKI8DY4vZx%2BtDNZzgdrXFfqR3y3khaWw7%2F3dSm1GGcym3rtz7O0iCpV0sF%2BOaU4Rh1qA%2Bo4V3yp17E7Ww1dqZIeRJcZ22n%2BitL4Mqaiyop8Ht2cvLH2ttK0Ujf3JF5BQvf8zoqtEb1o5%2FlWgJ31nXCQf838QJJGV8zHBybLvwNZ0iifN0%2BfKUvmdMbPAt0tNdNCgtgMJwfmTr%2B%2BsC94hkOUQE2%2B86bNi8lqUkz2pxWT3aCY8jLm84lJyY8%2FmpHTvh%2F9NHJSmpSTekI5aZeVk9qknLQTykm%2FrJy0JuWkn1BOxmXlpDcpJ%2BMIOeENSR7gqZxd%2F%2BLX343srrMpPeo85TcRbP5hy8hvf5WfbYeJu3zcoR%2FAyG%2FQWZbilhLKEU8jrc5ldWl8FF0qf5Eu7T1d9r3LqtFsUo3mCV1X67JyarKgyU%2FlTyIn67JyarKisY6paI5xCwGK50V%2FwF%2Bx9c4vbkvnMnWVoO7ZeenY7V3qEUMdxtBTiWFJSZTEpZkHnFDuC6it1sFjNbuqtdk9djpVPzAdXKTvv4VZIYgq5MHt9sfiKfv2N%2Fea%2B38%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

El diagrama muestra el flujo completo desde las fuentes de datos hasta la generación automática de órdenes de compra, incluyendo la rama de monitoreo continuo y el bucle de retroalimentación al pipeline.

---

*Documento elaborado para la entrega del Proyecto 6 – UD3. Fecha: abril 2026.*
