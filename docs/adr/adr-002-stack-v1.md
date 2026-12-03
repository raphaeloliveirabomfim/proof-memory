# ADR-002 · Stack do v1: Postgres local (PGlite + pgvector), sem serviço pago

**Status:** aceito

**Data:** 03/12/2026

**Substitui:** a infraestrutura do hackathon citada no ADR-001 (CockroachDB Cloud e Bedrock). O desenho do ADR-001 continua valendo.

## 1. Contexto

O ProofMemory nasceu no hackathon CockroachDB × AWS, com CockroachDB Cloud e Bedrock por exigência das regras. O hackathon terminou e o crédito de avaliação expirou. O projeto passa a ser de portfólio, com três restrições novas: custo zero, rodar com `npm install` em qualquer máquina e CI sem credenciais de nuvem.

## 2. Decisão

*Linguagens:* TypeScript rodando em Node 24. É uma das stacks mais usadas no dia a dia. Reduz a curva de aprendizado e comprova experiência no portfólio.

*Banco:* Postgres via PGlite. Apesar de ter apenas uma conexão e não funcionar para produção, usar o Postgres dentro do Node (sem Docker ou servidor) atende a demanda de um projeto para portfólio e evolução profissional.

*Busca por semelhança:* pgvector. É a extensão padrão do Postgres. Funciona da mesma forma no PGlite e em qualquer Postgres gerenciado (Cloud SQL, RDS, Neon). Se em algum momento sair do PGlite, a busca não muda.

*Embeddings:* modelo local, Gemini gratuito como opção. O modelo local não precisa de chave (custo) e o CI roda sem API externa. Apesar de aceitável para o objetivo, a qualidade é menor. O Gemini necessita de chave mas fica como opcional.

*Testes:* node:test. Já vem no Node mas tem menos recursos de mock que Jest ou Vitest.

*CI:* GitHub Actions. É gratuito em repositório público.

## 3. Alternativas consideradas

*CockroachDB + AWS:* exige conta e assinatura. Não é qualquer pessoa que consegue clonar e rodar o repositório.

*Postgres com Docker:* é Postgres real mas obriga instalação do Docker. Seria mais pesado mas com pouco ganho na demo.

*SQLite:* é leve mas o suporte a vetores é menos maduro que o pgvector e o SQL é diferente do Postgres.

*Banco vetorial dedicado:* No ADR-001, a mitigação de riscos era "cadeia e vetor no mesmo caminho de escrita". Com um banco de vetores separado, a memória fica em dois lugares. Assim, a cadeia de hashes não protege o que está no outro sistema. O ADR-002 mantém a promessa do ADR-001.

## 4. Consequências

*Positivas:* Qualquer pessoa clona e roda com `npm install` e `npm test`, sem conta em nenhum serviço.

*Negativas:* PGlite aceita apenas uma conexão, o node:test tem menos recursos, embeddings tem qualidade menor.

## 5. Riscos

- PGlite tem apenas uma conexão e testes em paralelo podem se atrapalhar. A mitigação é um banco novo em memória para cada teste.
- O modelo de embedding local tem que ser baixado na primeira vez, isso pode deixar o CI lento. A mitigação é cache do GitHub Actions.
- Embeddings do modelo local e do Gemini não são comparáveis entre si. Misturar os dois na mesma tabela complicaria a busca. A mitigação é guardar o nome do modelo junto com cada vetor e nunca misturar.

## Incerteza declarada

- **ASSUMPTION:** que PGlite com pgvector aguenta a escala da demo (centenas de memórias) com tempo aceitável; que o modelo local roda no CI gratuito sem estourar o tempo.
- **UNKNOWN:** onde guardar a âncora externa da cabeça da cadeia e o desempenho do `verifyChain`, que no v0 era O(n²).
- **EVIDENCE:** que o exercício `scratch/cadeia.mjs` detecta adulteração de um elo e a cadeia sozinha não detecta a reescrita de todos os elos.
