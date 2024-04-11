# Caderno PHP e banco de dados da Madu Diva

## Tutorial 1: Olá mundo PHP
Neste tutorial vamos ensinar a criar sua primeira página PHP.

* Tópicos;
* Baixar e Instalar o Xampp

Precisamos baixar o instalador do site: https://www.apachefriends.org/pt_br/index.html

* Rodar o Apache e o MySQL

Depois de instalado você acessa o Explorador de Arquivos do seu computador, entra no "Disco Local", acessa a pasta "xampp". Dentro da pasta "xampp" você procura o arquivo "xampp-control.exe". Com o xampp rodando você aperta "Star" nas opções Apache e MySQL.

* Criar arquivos index.php no VSCode

No Explorador de Arquivos você vai criar uma pasta nova, de preferencia na aba "Documentos". Abra o app VSCode e adicione sua pasta nova no Workspace. Com a pasta adicionada você seleciona a opção "novo arquivo" e dar o nome do arquivo de "index.php".

* Criar um arquivo basico HTML:5

Com a sua pasta nova aberta no Workspace e o arquivo "index.php" criado e aberto, você vai escrever na primeira linha do novo arquivo, "html5" e selecionar a opção "html:5".

* Inserir a tag PHP

Dentro do seu "novo arquivo" e com o HTML:5 criado, você vai até a tag "< body >" e escrever "<?php".

* Inserir comando ECHO

Abaixo da tag "<?php" você escreve o comando "echo" vai abrir aspas, escrever o que você quiser e fechar aspas.

##Tutorial 2: Como criar uma conexão entre o banco de dados mysql e uma página php

Claro, vou simplificar o passo a passo para criar uma conexão entre um banco de dados MySQL e uma página PHP:

**Estabelecendo a Conexão**

1. **Inserindo comando para mostrar mensagem:**
   No começo do arquivo PHP, escreva `echo "Conectando ao banco de dados...<br>";`. Isso vai exibir uma mensagem na página.

2. **Definindo as informações de conexão:**
   Logo abaixo, declare as informações do seu banco de dados, como o nome do servidor, nome de usuário, senha e nome do banco de dados. Por exemplo: 
   ```php
   $servidor = "localhost";
   $usuario = "nome_do_usuario";
   $senha = "senha_do_usuario";
   $nomedb = "nome_do_banco_de_dados";
   ```

3. **Estabelecendo a conexão:**
   Em seguida, use essas informações para se conectar ao banco de dados. Isso é feito assim:
   ```php
   $conn = new mysqli($servidor, $usuario, $senha, $nomedb);
   if ($conn->connect_error) {
       die("Conexão falhou: " . $conn->connect_error);
   }
   echo "Conectado ao banco de dados<br>";
   ```

4. **Movendo a pasta para o lugar correto:**
   Certifique-se de que a pasta do seu projeto está na pasta chamada "htdocs" do seu servidor local. Você pode acessar seu projeto via "https://localhost/nome_da_sua_pasta".

**Tutorial 3: Executando uma Consulta SQL**

1. **Iniciando a conexão:**
   Comece novamente iniciando a conexão com o banco de dados.

2. **Escrevendo e executando uma consulta SQL:**
   Logo abaixo, escreva uma consulta SQL para buscar dados do banco de dados, por exemplo:
   ```php
   $sql = "SELECT * FROM agenda";
   $result = $conn->query($sql);

   if ($result->num_rows > 0) {
       while ($row = $result->fetch_assoc()) {
           echo "ID: " . $row["id"] . " - Nome: " . $row["nome"] . " " . $row["sobrenome"] . "<br>";
       }
   } else {
       echo "0 resultados";
   }
   $conn->close();
   ```

3. **Testando no localhost:**
   Depois de salvar as mudanças, abra o navegador e acesse "https://localhost/nome_da_sua_pasta" para ver os resultados da consulta SQL sendo exibidos na página.

Certifique-se de substituir "nome_do_usuario", "senha_do_usuario", "nome_do_banco_de_dados" e "nome_da_sua_pasta" pelos valores corretos do seu banco de dados e projeto.

## Tutorial 4: Atividade 12 - Revisão
* Tópicos:
* Passo 1
É necessário usar o Xampp, caso não tenha baixado, baixe o instalador do site através desse site: https://www.apachefriends.org/pt_br/index.html

Depois de instalado você acessa o Explorador de Arquivos do seu computador, entra no "Disco Local", acessa a pasta "xampp". Dentro da pasta "xampp" você procura o arquivo "xampp-control.exe". Com o xampp rodando você aperta "Star" nas opções Apache e MySQL.

* Passo 2
Acesse o site "http://localhost/", depois entre em "phpMyAdin" e na sua esquerda clique em "Novo". Em seguida, crie o banco de dados com o nome "escola2".

* Passo 3
Crie uma tabela com o nome "agenda" e com 3 colunas.

Preencha os campos solicitados desse modo:
```
ID INT AUTO_INCREMENT PRIMARY, Nome VARCHAR tamanho 50, Telefone VARCHAR tamanho 20;
Usando o PRIMARY, os números do ID não serão repetidos e usando o VARCHAR você consegue adicionar caracteres.
```

* Passo 4
Clique em SQL para inserir todos os dados na tabela. Há uma maneira mais prática de colocar os dados e é essa:
```
INSERT INTO agenda (nome, telefone) 
VALUES ('Fulano','11970807090'),
('Beltrano','11990009999'),
('Ciclano', '11988281121');
A vírgula serve para separar um dado de outro e o ponto vírgula para poder executar o código.
```
* Passo 5
Se quiser conferir se tudo está certo ou então consultar todos os registros da tabela, é só ir em SQL e colocar esse código:
```
 SELECT * FROM `agenda`;
```