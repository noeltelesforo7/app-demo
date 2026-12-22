# Estrategias de branching

## 1. GitHub Flow

### Descripción
Se trabaja sobre una rama principal estable, normalmente `main`.
Cada cambio se desarrolla en una rama corta y se integra mediante Pull Request.

### Ventajas
- simple de entender
- ideal para entrega continua
- reduce complejidad operativa

### Riesgos
- requiere disciplina para mantener `main` estable
- menos adecuado si existen múltiples ciclos de release largos

### Cuándo usarlo
- productos web
- equipos pequeños o medianos
- entornos con despliegue frecuente

---

## 2. GitFlow

### Descripción
Usa ramas dedicadas como `main`, `develop`, `feature/*`, `release/*`, `hotfix/*`.

### Ventajas
- separación clara entre desarrollo, releases y hotfixes
- útil en procesos muy controlados

### Riesgos
- más complejo
- puede ralentizar la entrega
- genera overhead en equipos pequeños

### Cuándo usarlo
- entornos enterprise muy formales
- productos con ventanas de liberación bien definidas

---

## 3. Trunk-Based Development

### Descripción
Los cambios se integran frecuentemente a una rama principal o trunk, usando ramas muy cortas o incluso integración directa controlada.

### Ventajas
- acelera integración
- reduce divergencia de ramas
- favorece CI/CD

### Riesgos
- exige alta madurez en pruebas y automatización
- puede ser difícil para equipos sin disciplina técnica

### Cuándo usarlo
- equipos DevOps maduros
- plataformas con integración continua fuerte

---

## Recomendación por escenario

### Startup
Usaría GitHub Flow por simplicidad y velocidad.

### Banca o entorno altamente regulado
Usaría GitFlow o una variante controlada con reglas estrictas.

### Equipo de plataforma / habilitación
Usaría GitHub Flow o Trunk-Based Development con buenas protecciones y automatización.

---

## Estrategia recomendada para este laboratorio
Se adopta **GitHub Flow** con:
- rama principal `main`
- ramas cortas por cambio
- Pull Request obligatorio
- revisión antes de merge
- protección de rama principal