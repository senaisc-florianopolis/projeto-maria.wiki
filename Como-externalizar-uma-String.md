# Instruções Gerais 

Você encontrará as classes no pacote **br.senai.sc.edu.projetomaria.resource**.

Os arquivos externalizados são encontrados no diretório *src/main/resources*.

Em um arquivo de properties não devemos inserir espaço no nome da variável ou entre ela e o valor, nem é necessário aspas para o conteúdo. Exemplos:
- `var.exemplo=Valor de Exemplo` :heavy_check_mark: 
- `var exemplo=Valor de Exemplo` :x: 
- `var.exemplo = Valor de Exemplo` :x: 
- `var.exemplo="Valor de Exemplo"` :x: 

**IMPORTANTE**: O Projeto Maria é codificado em UTF-8, porém os arquivos properties devem ser em ISO8859-1.

## Mensagens

### Passo 1

1. Abra o arquivo *messages.properties*.
2. Verifique se já existe algum grupo de mensagens para a que deseja incluir. 
    
    Se não existir, inclua um novo bloco (ex. `# Exemplo`).

3. Inclua uma variável e o valor dela. 

   Exemplo: `var.exemplo=texto de exemplo`  

### Passo 2

1. Abra a classe Messages.
2. Verifique se já existe algum grupo de mensagens para a que deseja incluir. 

    Se não existir, inclua um novo bloco (ex. `// Exemplo`).

3. Inclua a variável da mensagem. 

   Exemplo: `public static final String VAR_EXEMPLO = ResourceManager.getMessage("var.exemplo"); //$NON-NLS-1$`

### Passo 3

1. Abra a classe que você precisa inserir a mensagem.
2. Use a mensagem.

    Exemplo: `LOGGER.info(Messages.VAR_EXEMPLO);`

## SQL

### Passo 1

1. Abra o arquivo *sql.properties*.
2. Verifique se já existe algum grupo de SQL para a que deseja incluir. 

    Se não existir, inclua um novo bloco (ex. `# SQL Exemplo`).

3. Inclua uma variável e o valor dela. 

   Exemplo: `sql.exemplo=SELECT * FROM exemplo;`  

### Passo 2

1. Abra a classe SQL.
2. Verifique se já existe algum grupo de SQL para a que deseja incluir. 

    Se não existir, inclua um novo bloco (ex. `// Exemplo`).

3. Inclua a variável da mensagem. 

   Exemplo: `public static final String SQL_EXEMPLO;`

4. Inicialize a variável dentro do bloco `static`.

   Exemplo: `SQL_EXEMPLO = ResourceManager.getSQL("exemplo.relatorio"); //$NON-NLS-1$`

### Passo 3

1. Abra a classe que você precisa inserir a mensagem.
2. Use o SQL.

    Exemplo: `String sql = SQL.SQL_EXEMPLO);`