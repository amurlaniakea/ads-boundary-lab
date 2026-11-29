# AdS-Boundary-Lab

**Demo interactiva en vivo:** [amurlaniakea.github.io/ads-boundary-lab](https://amurlaniakea.github.io/ads-boundary-lab/)

![Vista previa de AdS-Boundary-Lab](assets/preview.png)

Laboratorio web interactivo de juguete (0 dependencias externas) que visualiza la intuición geométrica de la correspondencia **AdS/CFT** mediante un modelo bidimensional del **Disco de Poincaré** ($AdS_2$) y su frontera circular ($S^1$).

## Qué muestra la simulación

* **Bulk hiperbólico ($AdS_2$):** Al hacer clic y arrastrar dentro del disco unidad ($|z| < 1$), se calculan analíticamente geodésicas mediante transformaciones de Möbius $T_{P_0}(w) = \frac{w + P_0}{1 + \overline{P_0}w}$, generando arcos ortogonales al borde.
* **Proyección holográfica UV/IR:** El movimiento de la partícula se proyecta dinámicamente sobre la circunferencia frontera mediante un propagador tipo núcleo de Poisson:
  * **Cerca del centro ($r \to 0$, régimen IR):** La señal en el borde es ancha y difusa (baja energía / bajas frecuencias).
  * **Cerca del borde ($r \to 1$, régimen UV):** La señal en el borde es estrecha y localizada (alta energía / altas frecuencias).
* **Controles en tiempo real:** Ajuste de velocidad hiperbólica, decaimiento del rastro en la frontera, lanzamiento de haces múltiples y preset comparativo UV/IR.

## Honestidad pedagógica

Este proyecto calcula una **métrica estática hiperbólica pura** en el disco de Poincaré y un mapeo cinemático hacia el borde para ilustrar de forma visual la relación de escalas UV/IR del principio holográfico. **No** simula la acción completa de supergravedad cuántica de tipo IIB (como en $AdS_5 \times S^5$), ni dinámicas de campo cuántico completas ni retroreacción gravitatoria.

## Licencia

Este proyecto se distribuye bajo la licencia **GNU Affero General Public License v3.0 o posterior (AGPL-3.0-or-later)**. Consulta el archivo [LICENSE](LICENSE) para más detalles.

## 📧 Contacto

- **Autor**: Pedro Sordo Martínez
- **e-mail**: amurlaniakea@gmail.com
- **Hugging Face**: [MagoPredator](https://huggingface.co/MagoPredator)
