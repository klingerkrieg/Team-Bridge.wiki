Para que todos os testes executem adequadamente é necessário configurar uma base de dados que servirá para testes temporários.

Para isso inicie o MysqlServer e crie um schema, execute o mysql_schema.sql no schema criado.

Configure os dados para acesso à esse schema em:
``
clientUnitTest >> dbConfig.h
``
Após a configuração, basta entrar na aba "Test Explorer" e executar "Run All"

Recomenda-se sempre criar um novo teste unitário para cada novo tipo de gesto criado, isso garante menos erros e maior manutenibilidade no seu projeto.