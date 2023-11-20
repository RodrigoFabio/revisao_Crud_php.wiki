
# MySQLi e PDO: Extensões de Banco de Dados PHP
### Introdução
O PHP é uma linguagem de programação utilizada no backend, ela é frequentemente usada para desenvolver aplicações web. Uma parte importante do desenvolvimento web em PHP é a interação com bancos de dados. Para isso, o PHP oferece várias extensões que permitem a conexão e manipulação de bancos de dados. Duas dessas extensões são o ***MySQLi (MySQL Improved) e o PDO (PHP Data Objects)***.

**```O que são MySQLi e PDO?```**
## 1️⃣  MySQLi
O MySQLi é uma extensão PHP que fornece uma interface orientada a objetos para acessar um banco de dados *MySQL*. O MySQLi suporta **consultas preparadas**, que são uma maneira segura de executar consultas SQL que contêm dados fornecidos pelo usuário. Ele também suporta transações, que permitem agrupar várias operações de banco de dados em uma única operação atômica 1.
 ### QUE PORRA SÃO CONSULTAS PREPARADAS ????😭😭😭😭😭😭
 As consultas preparadas servem para evitar e entrada de dados maliciosos por parte do usuário, com as consultas preparadas conseguimos diferenciar o que de fato é uma *query sql* do que de fato é o *dado inserido pelo usuario*.
    Sendo assim, se o usuario tentar algo malicioso como ```OR userID =1```  a nossa query SQL nao iria confundir isso com um código SQL pois ela foi preparada antes.
    
*EXEMPLO:*
    
```
    $sql = "SELECT * FROM livro WHERE id == ?"; 
    $querySelect = $this->mysqli->prepare($sql);
```

## 2️⃣PDO
O PDO, por outro lado, é uma camada de abstração de dados que permite que você trabalhe com *vários tipos de bancos de dados*, não apenas MySQL. Isso torna o PDO uma escolha mais flexível se você planeja mudar de banco de dados no futuro. Além disso, o PDO suporta consultas preparadas e transações, assim como o MySQLi. O PDO também oferece um melhor tratamento de erros, com a disponibilidade de blocos try-catch para capturar e lidar com erros de banco de dados 1.

## Por que MySQLi e PDO?🤨🤨🤨
A razão para usar o MySQLi ou o PDO em vez da extensão MySQL mais antiga é principalmente a segurança. As extensões mais recentes, MySQLi e PDO, suportam consultas preparadas, que são uma maneira segura de executar consultas SQL que contêm dados fornecidos pelo usuário. Isso pode ajudar a prevenir ataques de injeção SQL, que são uma forma comum de ataque de segurança em aplicações web.

## Exemplos de Conexão
### MySQLi
Aqui está um exemplo de como conectar a um banco de dados MySQL usando o MySQLi:
```
<?php
$servername = "localhost";
$username = "username";
$password = "password";
// Criar conexão
$conn = new mysqli($servername, $username, $password);
// Verificar conexão
if ($conn->connect_error) {
   die("Falha na conexão: " . $conn->connect_error);
}
echo "Conectado com sucesso";
?>
```
Neste exemplo, primeiro definimos o nome do servidor, o nome de usuário e a senha. Em seguida, criamos uma nova conexão usando a função new *mysqli()*. Se a conexão falhar, a função connect_error retornará uma mensagem de erro, que podemos então imprimir usando a função die() 1.

### PDO
Aqui está um exemplo de como conectar a um banco de dados MySQL usando o PDO:
```
<?php
$host = 'localhost';
$db  = 'testdb';
$user = 'root';
$pass = 'password';
$charset = 'utf8mb4';

$dsn = "mysql:host=$host;dbname=$db;charset=$charset";
$opt = [
   PDO::ATTR_ERRMODE           => PDO::ERRMODE_EXCEPTION,
   PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
   PDO::ATTR_EMULATE_PREPARES  => false,
];
$pdo = new PDO($dsn, $user, $pass, $opt);
?>
```

Neste exemplo, primeiro definimos o host, o nome do banco de dados, o nome de usuário, a senha e o conjunto de caracteres. Em seguida, criamos uma string de conexão DSN (Data Source Name) que contém essas informações. Depois disso, definimos algumas opções para a conexão PDO e, finalmente, criamos uma nova conexão PDO usando a função new *PDO()* 

### Conclusão
Em resumo, tanto o MySQLi quanto o PDO são extensões poderosas e flexíveis para trabalhar com bancos de dados MySQL em PHP. A escolha entre os dois geralmente depende das necessidades específicas do seu projeto e da sua preferência pessoal.

