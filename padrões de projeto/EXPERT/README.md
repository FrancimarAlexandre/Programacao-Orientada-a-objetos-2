```mermaid
classDiagram
    class Venda {
        -data
        +total() char
    }
    class Item {
        -quantidade
    }
    class Produto {
        -preço
    }
    Venda --|>"N" Item
    Item --|>"1" Produto
   
```