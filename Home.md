Welcome to the real-time-quote wiki!

## # Instruções para instalação no ambiente local

1- Crie um arquivo chamado .env e adicione as variáveis necessárias. Exemplo:
`PORT=3000 MONGODB_URI=mongodb://localhost:27017/sua-base OPENROUTER_API_KEY=sk-xxxxx`

2- Na raiz do projeto (onde está o package.json), execute: `npm install`
Isso vai instalar todas as dependências listadas em "dependencies" e "devDependencies" no package.json.

3- Rodar o projeto.
Execute o comando: `npm start` Se tudo estiver ok. Esse será o retorno esperado no terminal:

Conectado ao MongoDB Servidor rodando na porta 3000

4- Testar a API
Faça requisições com curl, Postman ou outro cliente para endpoints como:

`POST http://localhost:3000/api/chat Content-Type: application/json`

`{ "userId": "123", "prompt": "Como está a cotação do dólar hoje?" }`

**Obs: Foi utilizado uma model gratuita no Open Router, portanto existem limitações em obter a cotação em tempo real.**

## # Desenho - Arquitetura

![](https://github.com/leonardogarcia/real-time-quote/blob/develop/docs/Arquitetura.jpg)

## # Requisitos

1. Apresentar uma proposta de escalonamento para casos de oscilação de carga;

-> API Serverless com AWS Lambda + API Gateway, pois permite escalar de forma automática sob demanda e evita a necessidade de gerenciar servidores ou clusters.

2. Apresentar uma proposta de observabilidade;

-> AWS CloudWatch Logs: Consigo registrar requisições, tempo de resposta, erros, timeout e dados da API externa.
-> CloudWatch Alarms: Identificar Alta latência, falhas de conexão com OpenRouter e falhas de escrita no MongoDB.

3. Justificar a escolha da solução de banco de dados;

-> MongoDB Atlas: Banco NoSQL ideal para documentos JSON. Otimização na leitura e escrita de documentos. Flexibilidade de Schema. Foco em agilidade e escalabilidade horizontal. Possui integração nativa com AWS.

4. Em caso de falha de alguma dependência, qual seria a estratégia para não impactar
o cliente;

-> MongoDB: se indisponível, salvar no SQS para persistência posterior com Lambda de reprocessamento;
-> OpenRouter: Retry exponencial (até 3 tentativas) com axios-retry. Fallback para uma mensagem padrão. Salvar erro e entrada em DLQ (SQS) para retry posterior;
-> Lambda timeout: Ajusta timeout com base na latência do OpenRouter.