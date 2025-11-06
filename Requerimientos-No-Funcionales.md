| ID | Requerimiento |
|----|---------------|
| RNF01 | **Seguridad**: almacenamiento seguro (no guardar contraseñas en claro), uso de tokens; en producción, HTTPS. |
| RNF02 | **Rendimiento**: vistas responden < 2 s con datasets locales pequeños. |
| RNF03 | **Usabilidad/Accesibilidad**: tipografías legibles, contraste AA, acciones claras. |
| RNF04 | **Mantenibilidad**: arquitectura por capas (UI, dominio, datos) y componentes reutilizables. |
| RNF05 | **Confiabilidad**: manejo de errores y estados vacíos; pruebas básicas en lógica (simulador). |

> Nota: Para clase se puede usar **persistencia local** (SQLite/Room/CoreData/AsyncStorage). Si desean nube, simular con un JSON local o un mock API.