# Actividad 2 · Árbol Binario de Búsqueda (ABB)

Estructuras de Datos. Implementación de un ABB de `Integer` en el paquete `bst`.

## Qué hay que entregar

- `bst/Node.java`: nodo del árbol.
- `bst/BinarySearchTree.java`: `insert`, `delete`, `inorder`, `preorder`, `postorder`.
- `bst/Main.java`: pruebas de todos los métodos.
- Memoria (10 % de la nota) con capturas de todos los métodos, incluidos `Node` y `Main`.
- Sin colecciones de Java: todo escrito a mano.

## Reparto

| Quién  | Parte |
|--------|-------|
| Gerard | `Node`, esqueleto de `BinarySearchTree` y `Main` |
| Jaime  | `insert`, integración y memoria final |
| Albert | `delete` |
| Tomás  | Recorridos (`inorder`, `preorder`, `postorder`) |

Cada uno escribe su apartado de la memoria.

## Cómo trabajar

1. Clonar: `git clone https://github.com/JiameJimenez/abb-estructuras-datos.git`
2. Crear una rama para tu parte: `git checkout -b delete` (o `insert`, `recorridos`, `esqueleto`).
3. Hacer commits pequeños y subir la rama: `git push -u origin <tu-rama>`.
4. Abrir un Pull Request hacia `main`; Jaime lo revisa y lo integra.
5. Antes de empezar cada día: `git checkout main && git pull`.

Orden recomendado: primero se integra el esqueleto de Gerard (`Node` + clase vacía), y sobre él cada uno añade su método.

El código va en `src/bst/`.
