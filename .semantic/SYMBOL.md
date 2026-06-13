# Symbol Registry

## Objetivo
Registrar o significado dos símbolos do sistema. Cada símbolo recebe um ID permanente.

---

## Instruções para Símbolos
Cada símbolo deve ter seu próprio arquivo em `SYMBOLS/` com o nome `SYM_XXXXXX.md`, onde `XXXXXX` é um número sequencial de 6 dígitos.

### Campos do Arquivo de Símbolo
- **symbol_id**: ID único do símbolo (ex: SYM_000001)
- **name**: Nome do símbolo (ex: AuthService, validateUser, etc.)
- **file**: Caminho do arquivo onde o símbolo está definido
- **what**: O que este símbolo é/representa
- **why**: Por que este símbolo existe
- **goal**: Qual é o objetivo deste símbolo
- **business_value**: Qual é o valor de negócio deste símbolo

---

## Instruções para IA
1. Sempre que criar um novo símbolo (função, classe, módulo, etc.), registre-o aqui.
2. Atribua um ID único sequencial (SYM_000001, SYM_000002, etc.).
3. Preencha todos os campos do arquivo de símbolo.
4. Se um símbolo for modificado significativamente, atualize seu arquivo.

---

## Autoria
Criado por [Everson Mayer](https://github.com/everctba) em 2026-06-13
