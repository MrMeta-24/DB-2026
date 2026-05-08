# DB-2026
# README - Explicação dos Triggers do Sistema Biblioteca

## Objetivo

Este documento explica o funcionamento dos **triggers** utilizados no banco de dados da biblioteca.
Os triggers são usados para automatizar validações e regras do sistema.

---

# Trigger 1 - Verificação de Título do Livro

## Objetivo

Impedir que livros sejam cadastrados ou atualizados sem título.

---

## Função

```sql
CREATE OR REPLACE FUNCTION titulo_verificacao()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.titulo IS NULL OR NEW.titulo = '' THEN
        RAISE EXCEPTION 'Livro precisa de título';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### Explicação

* `NEW.titulo`

  * Representa o novo valor do campo `titulo`.

* `IS NULL`

  * Verifica se o título não foi informado.

* `= ''`

  * Verifica se o título está vazio.

* `RAISE EXCEPTION`

  * Gera um erro e impede a operação.

* `RETURN NEW`

  * Permite continuar o INSERT/UPDATE caso esteja correto.

---

## Trigger

```sql
CREATE TRIGGER trig_veri_titulo
BEFORE INSERT OR UPDATE ON Livro
FOR EACH ROW
EXECUTE FUNCTION titulo_verificacao();
```

### Explicação

* `BEFORE`

  * Executa antes da operação.

* `INSERT OR UPDATE`

  * Funciona em inserção e atualização.

* `FOR EACH ROW`

  * Executa para cada linha alterada.

* `EXECUTE FUNCTION`

  * Chama a função criada.

---

## Exemplo

```sql
INSERT INTO Livro (titulo, autor, codigo_sessao)
VALUES (NULL, 'Autor Teste', 1);
```

### Resultado

Erro:

```sql
Livro precisa de título
```

---

# Trigger 2 - Verificação de E-mail

## Objetivo

Garantir que todo usuário possua um e-mail válido.

---

## Função

```sql
CREATE OR REPLACE FUNCTION email_verificacao()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.email IS NULL OR NEW.email = '' THEN
        RAISE EXCEPTION 'O usuário deve possuir um e-mail válido';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## Trigger

```sql
CREATE TRIGGER trig_ver_titulo
BEFORE INSERT OR UPDATE ON Usuario
FOR EACH ROW
EXECUTE FUNCTION email_verificacao();
```

---

## Exemplo

```sql
INSERT INTO Usuario (nome, email)
VALUES ('Carlos', '');
```

### Resultado

Erro:

```sql
O usuário deve possuir um e-mail válido
```

---

# Trigger 3 - Data Automática do Empréstimo

## Objetivo

Salvar automaticamente a data e hora atual do empréstimo.

---

## Função

```sql
CREATE OR REPLACE FUNCTION salvar_data()
RETURNS TRIGGER AS $$
BEGIN
    NEW.data_hora = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### Explicação

* `NOW()`

  * Retorna a data e hora atual do sistema.

* O valor digitado manualmente será substituído.

---

## Trigger

```sql
CREATE TRIGGER trig_salvar_data
BEFORE INSERT ON Emprestimo
FOR EACH ROW
EXECUTE FUNCTION salvar_data();
```

---

## Exemplo

```sql
INSERT INTO Emprestimo (data_hora, matricula_usuario, data_devolucao)
VALUES ('2000-01-01 00:00:00', 2, '2025-06-10');
```

### Resultado

O banco salva:

```sql
Data e hora atual do sistema
```

---

# Trigger 4 - Limite de Empréstimos

## Objetivo

Impedir que um usuário tenha mais de 3 empréstimos cadastrados.

---

## Função

```sql
CREATE OR REPLACE FUNCTION verificar_limite_emprestimos()
RETURNS TRIGGER AS $$

DECLARE
    total_emprestimos INT;

BEGIN

    SELECT COUNT(*)
    INTO total_emprestimos
    FROM Emprestimo
    WHERE matricula_usuario = NEW.matricula_usuario;

    IF total_emprestimos >= 3 THEN
        RAISE EXCEPTION 'Usuário já possui 3 empréstimos cadastrados';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## Explicação

* `DECLARE`

  * Cria variáveis locais.

* `COUNT(*)`

  * Conta quantos empréstimos o usuário possui.

* `INTO total_emprestimos`

  * Guarda o resultado na variável.

* `IF total_emprestimos >= 3`

  * Verifica se já existem 3 empréstimos.

* `RAISE EXCEPTION`

  * Bloqueia o novo empréstimo.

---

## Trigger

```sql
CREATE TRIGGER trig_limite_emprestimos
BEFORE INSERT ON Emprestimo
FOR EACH ROW
EXECUTE FUNCTION verificar_limite_emprestimos();
```

---

## Exemplo

```sql
INSERT INTO Emprestimo (data_hora, matricula_usuario, data_devolucao)
VALUES (NOW(), 1, '2025-06-01');
```

### Resultado

Caso o usuário já tenha 3 empréstimos:

```sql
Usuário já possui 3 empréstimos cadastrados
```

---
