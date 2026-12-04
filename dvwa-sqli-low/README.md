# DVWA - SQL Injection (nível Low)

## Objetivo
Explorar uma vulnerabilidade de SQL Injection no DVWA para extrair 
credenciais de usuários e quebrar os hashes.

## Ambiente
- DVWA rodando via Docker no Ubuntu
- Nível de segurança: Low

## Passo a passo
1. Testado o campo User ID com `1' OR '1'='1`, confirmando a injeção
2. Descoberto o número de colunas com `ORDER BY`
3. Extraídos usuário e senha com:
   `1' UNION SELECT user, password FROM users-- -`
4. Hashes MD5 quebrados com hashcat (modo 0) usando a wordlist rockyou

## Resultado
4 contas comprometidas, incluindo a conta `admin` com a senha "password"

## Causa raiz
A aplicação concatena a entrada do usuário direto na query SQL, 
sem usar prepared statements nem validação de entrada.

## Correção recomendada
Usar prepared statements (queries parametrizadas) e nunca confiar 
em entrada do usuário sem sanitização.
