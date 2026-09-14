# POO — Herencia y Polimorfismo con Modelos de IA

Programación 2, Unidad 1: programación orientada a objetos aplicada a inteligencia artificial. Jerarquía de clases que modela el ciclo de vida común de cualquier modelo de aprendizaje automático.

## La jerarquía

`ModeloIA` es la clase base y define el contrato que todo modelo debe cumplir:

| Método | Propósito |
| --- | --- |
| `entrenar(datos)` | Ajusta el modelo a un conjunto de datos |
| `predecir(entrada)` | Devuelve una predicción |
| `evaluar()` | Informa el desempeño del modelo |

De ella heredan dos clases hijas que sobrescriben `entrenar` y `predecir` con comportamiento propio:

- **`ClasificadorIA`** — asigna una categoría a la entrada.
- **`RegresorIA`** — devuelve un valor numérico continuo.

El resultado es polimorfismo: el mismo método invocado sobre objetos distintos produce comportamientos distintos, que es exactamente cómo una biblioteca real expone modelos intercambiables detrás de una interfaz común.

## Ejecución

Abrir `Guerra_Paul_Programacion2_Segunda_Autonoma.ipynb` y ejecutar las celdas en orden.

---

**Paúl Andrés Guerra Vicuña** · Programación 2 · Ingeniería en Ciencias de Datos e Inteligencia Artificial · Universidad Nacional de Chimborazo (UNACH)
