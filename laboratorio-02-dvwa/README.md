## 1. Análise da requisição HTTP

Foi realizada uma tentativa manual de autenticação no módulo Brute Force do DVWA.

**Características identificadas:**
- Método HTTP: GET.
- Endpoint: `/dvwa/vulnerabilities/brute/`.
- Parâmetros: `username`, `password` e `Login`.
- Código de resposta: HTTP 200 OK.
- Resultado: autenticação recusada.
- Nível de segurança configurado: High.

Os dados de autenticação foram enviados como parâmetros da URL. Essa característica pode expor credenciais no histórico do navegador e nos registros do servidor.

## 2. Preparação da wordlist

Foi criada uma wordlist pequena para o teste controlado de autenticação, contendo senhas de exemplo.

O objetivo é avaliar o comportamento do formulário diante de tentativas automatizadas e documentar os mecanismos de proteção existentes.

## 3. Resultados

A tentativa manual com credenciais incorretas retornou a mensagem:

`Username and/or password incorrect.`

A resposta HTTP 200 OK indica que a página foi processada normalmente, não que a autenticação foi bem-sucedida.

Os resultados dos testes automatizados serão registrados após sua execução.
