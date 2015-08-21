Issues to do:
* [Login User](https://github.com/tecnico-softeng-distsys-2015/A_14_04_52-project/issues/1)
* [Create User](https://github.com/tecnico-softeng-distsys-2015/A_14_04_52-project/issues/2)
* [Remove User](https://github.com/tecnico-softeng-distsys-2015/A_14_04_52-project/issues/3)
* [Create Spread Sheet](https://github.com/tecnico-softeng-distsys-2015/A_14_04_52-project/issues/4)
* [Assign Literal to Cell](https://github.com/tecnico-softeng-distsys-2015/A_14_04_52-project/issues/5)
* [Assign Reference to Cell](https://github.com/tecnico-softeng-distsys-2015/A_14_04_52-project/issues/6)
* [Export Document](https://github.com/tecnico-softeng-distsys-2015/A_14_04_52-project/issues/7)
* [Grant Permissions](https://github.com/tecnico-softeng-distsys-2015/A_14_04_52-project/issues/8)

Test Cases:
* **Create Spread Sheet Test Case:**

| Lines        | Columns          | Name     | Token        | RESULT |
| -------------|:----------------:|:--------:|:------------:|:------:|
| 0            | ANY              | ANY      | ANY          | FAIL   |
| ANY          | 0                | ANY      | ANY          | FAIL   |
| NEG          | ANY              | ANY      | ANY          | FAIL   |
| ANY          | NEG              | ANY      | ANY          | FAIL   |
| ANY          | ANY              | EMPTY    | ANY          | FAIL   |
| ANY          | ANY              | ANY      | EMPTY        | FAIL   |
| ANY          | ANY              | ANY      | INVALID      | FAIL   |
| ANY          | ANY              | ANY      | EXPIRED      | FAIL   |
| ANY          | ANY              | ANY      | UNAUTHORIZED | FAIL   |
| POS          | POS              | NEW      | AUTHORIZED   | SUC    |
| POS          | POS              | EXISTING | AUTHORIZED   | SUC    |

* **Assign Literal to Cell Test Case:**

|  Value  |     Cell     | Spread Sheet ID |     Token    | RESULT |
|:-------:|:------------:|:---------------:|:------------:|:------:|
|  EMPTY  |      ANY     |      ANY        |      ANY     |  FAIL  |
|   ANY   |     EMPTY    |      ANY        |      ANY     |  FAIL  |
|   ANY   |      ANY     |      ANY        |     EMPTY    |  FAIL  |
| NOT INT |      ANY     |      ANY        |      ANY     |  FAIL  |
| INVALID |      ANY     |      ANY        |      ANY     |  FAIL  |
|   ANY   |    INVALID   |      ANY        |      ANY     |  FAIL  |
|   ANY   | OUT OF RANGE |      ANY        |      ANY     |  FAIL  |
|   ANY   |      ANY     |    INVALID      |      ANY     |  FAIL  |
|   ANY   |      ANY     |      ANY        |    INVALID   |  FAIL  |
|   ANY   |      ANY     |      ANY        |    EXPIRED   |  FAIL  |
|   ANY   |      ANY     |      ANY        | UNAUTHORIZED |  FAIL  |
|  VALID  |   IN RANGE   |     VALID       |  AUTHORIZED  |   SUC  |

* **Assign Reference to Cell Test Case:**

|     Cell     | Cell Referenced | Spread Sheet ID |     Token    | RESULT |
|:------------:|:---------------:|:---------------:|:------------:|:------:|
|     EMPTY    |       ANY       |       ANY       |      ANY     |  FAIL  |
|      ANY     |      EMPTY      |       ANY       |      ANY     |  FAIL  |
|      ANY     |       ANY       |       ANY       |     EMPTY    |  FAIL  |
|    INVALID   |       ANY       |       ANY       |      ANY     |  FAIL  |
|      ANY     |     INVALID     |       ANY       |      ANY     |  FAIL  |
| OUT OF RANGE |       ANY       |       ANY       |      ANY     |  FAIL  |
|      ANY     |   OUT OF RANGE  |       ANY       |      ANY     |  FAIL  |
|      ANY     |       ANY       |     INVALID     |      ANY     |  FAIL  |
|      ANY     |       ANY       |       ANY       |    INVALID   |  FAIL  |
|      ANY     |       ANY       |       ANY       |    EXPIRED   |  FAIL  |
|      ANY     |       ANY       |       ANY       | UNAUTHORIZED |  FAIL  |
|   IN RANGE   |     IN RANGE    |      VALID      |  AUTHORIZED  |   SUC  |

* **Export Document Test Case:**

| Spread Sheet ID |     Token    | RESULT |
|:---------------:|:------------:|:------:|
|     INVALID     |      ANY     |  FAIL  |
|   NOT EXISTENT  |      ANY     |  FAIL  |
|      VALID      |     EMPTY    |  FAIL  |
|      VALID      |    INVALID   |  FAIL  |
|      VALID      |    EXPIRED   |  FAIL  |
|      VALID      | UNAUTHORIZED |  FAIL  |
|      VALID      |  AUTHORIZED  |   SUC  |