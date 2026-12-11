---
name: dossie-consultor
description: "Gera um dossiê em Markdown de um módulo do projeto, autocontido e em linguagem de negócio (sem código), para submeter a um consultor externo — pessoa ou outro agente de IA (Kimi, DeepSeek, ChatGPT etc.) — e receber crítica, observações e insights sobre as regras de negócio. Use quando o usuário pedir dossiê, parecer externo, segunda opinião, \"levar para um consultor\", \"submeter a outro olhar\", \"execute a skill dossie-consultor <módulo>\", ou /dossie-consultor. Também use quando ele trouxer de volta a resposta de um consultor para ser triada."
---

<!-- argument-hint: <módulo ou tema, ex.: "disputa de preços nas licitações eletrônicas"> -->

# Dossiê para consultor externo

Gera **um único arquivo .md** que uma pessoa (ou outra IA) **sem acesso ao repositório** consiga ler e, a partir dele, criticar as **regras de negócio** de um módulo. O documento não serve para revisar código: a pergunta é se o que fazemos faz sentido, onde estamos errando e o que deixamos de ver.

## Passo a passo

1. **Identificar o módulo.** Use o argumento. Se for ambíguo (dois módulos possíveis), pergunte uma vez, com as opções. Se não houver argumento, use o módulo em que a sessão está trabalhando e diga qual escolheu.
2. **Ler na ordem:**
   - CLAUDE.md, AGENTS.md, README, REQUIREMENTS, ARCHITECTURE, STEPS (o contexto macro);
   - os documentos do módulo (decisões, medições, manual);
   - **só então** o código, e apenas para extrair as regras que de fato rodam: limiares, pesos, filtros, exceções.
   **Quando o código e o documento divergem, vale o código, e a divergência entra no dossiê como achado.**
3. **Escrever** no modelo abaixo, em `docs/consultoria/AAAA-MM-DD-<modulo>.md`, ou em `outputs/` se o projeto não tiver `docs/`.
4. **Conferir** com a lista de verificação do fim e corrigir antes de entregar.
5. **Entregar:** o caminho do arquivo, o tamanho (palavras) e as 3 perguntas centrais, numa linha cada. Não colar o dossiê no chat.

## Modelo do dossiê

```markdown
# Dossiê para consultoria: <módulo> — <projeto>
Data: AAAA-MM-DD · Versão do projeto: <commit curto ou data> · Preparado para leitura externa

## 0. Para quem vai ler (instruções ao consultor)
Você está recebendo um recorte de um projeto em andamento. Não precisa conhecer código.
Pedimos: (1) críticas às regras de negócio e às premissas; (2) riscos (jurídicos, estatísticos, éticos, de reputação);
(3) o que deixamos de considerar; (4) alternativas que você adotaria. Discorde à vontade.
As perguntas em que mais queremos ajuda estão na seção 8.

Formato da resposta, nesta ordem:
1. **Sumário executivo:** de 5 a 8 pontos, o mais grave primeiro.
2. **Crítica por regra:** pela numeração do dossiê ("R3: ...").
3. **Lacunas:** o que não está no documento, numa tabela com lacuna, por que importa e como fechar.
4. **Respostas às perguntas da seção 8,** uma a uma. Diga o que faria **se só pudesse fazer uma coisa**.
5. **Ações priorizadas:** tabela com prioridade (P0 a P3), ação, custo estimado, impacto e o que resolve.
6. **Resumo final:** o que é certeza, o que é provável e o que é palpite.

Marque cada afirmação com um destes níveis:
- **[certeza]:** decorre da lógica, da matemática ou de fato verificável;
- **[provável]:** depende de uma checagem barata, e diga qual;
- **[palpite]:** opinião informada.

Toda afirmação jurídica ou de jurisprudência marcada como [certeza] traz a fonte conferível (número da norma ou da decisão e onde achá-la). Sem fonte, marque [provável].

## 1. O projeto em uma página
O que é, para quem, o problema público que resolve, de onde vêm os dados, o que entrega (site, painel, relatório),
e os limites que nos impusemos (legais, éticos, de privacidade). No máximo 250 palavras.

## 2. O módulo
- Pergunta de negócio que ele responde (uma frase).
- Quem usa o resultado e para decidir o quê.
- Onde ele se encaixa no projeto (o que vem antes, o que usa a saída).

## 3. Dados
Tabela: fonte | o que traz | período e volume | limitações conhecidas.
Cada número com data e origem. O que **não** temos, e como isso pode enviesar o resultado.

## 4. Regras de negócio em vigor
Numeradas (R1, R2, ...). Para cada uma: a regra em português simples · por que existe · origem (decisão de quem, quando,
ou norma legal) · exemplo concreto inventado (nunca caso real identificável).

## 5. O que medimos e o que deu
Para cada medição: a pergunta, o método em leigo, o resultado com números e incerteza (intervalo),
e a leitura ("o que isso quer dizer"). Resultado ruim também entra. Diga também:
- quantos casos positivos sustentam cada número;
- o menor efeito que o teste conseguiria detectar. Um resultado nulo só descarta efeitos maiores que esse, e o texto tem de dizer isso;
- quantas comparações foram feitas no total, e qual delas era a principal, escolhida antes de rodar;
- que testes de falsificação foram feitos (placebo, resultado que não deveria mudar) ou que não foram feitos.

## 6. Decisões tomadas e alternativas descartadas
Tabela: decisão | alternativa descartada | por quê.

## 7. O que nos preocupa
Pontos fracos que já conhecemos: vieses, vazamento de informação, amostras pequenas, divergências encontradas entre documento e implementação.
Para cada viés óbvio (tamanho ou exposição, homônimo, endereço de contador, vazamento, quem fica fora do universo e por quê),
diga em uma linha **o que já fazemos contra ele** e o que falta.
Diga também, para cada sinal, se ele é **fato registral** (um registro público que se confere) ou **risco estatístico** (padrão inferido).
Os dois têm defesa jurídica diferente.

## 8. Perguntas para o consultor
De 3 a 7 perguntas específicas e respondíveis com o que está no dossiê. Nada de "o que você acha?".

## 9. Glossário
Todo termo técnico, jurídico, estatístico ou sigla que aparece acima.
```

## Regras de escrita

- **Autocontido.** Nada de "ver arquivo X", link interno, nome de função, tabela de banco ou caminho do servidor. Se algo é necessário para entender, entra resumido no próprio texto.
- **Negócio, não código.** Uma regra se escreve "empresa com contrato nos 3 anos anteriores entra no universo", nunca `WHERE data_contratacao > ...`.
- **Verificado separado de suposto.** Marque **[não verificado]** o que não foi conferido contra dado ou fonte real.
- **Números com data e origem**, e incerteza quando houver (intervalo de confiança, tamanho da amostra).
- **Dizer o que já se faz contra cada viés óbvio** (tamanho, homônimo, contador em comum, vazamento, quem é excluído do universo e por quê). Sem isso, o consultor gasta a crítica no que já está resolvido. Lição do primeiro uso, em 11/12/2026.
- **Conferir na base antes de citar um risco.** Se o dossiê diz que um campo pode ter certo valor ("pode incluir procurador"), confira os valores reais primeiro. Um risco que não existe vira crítica e ação inútil do consultor. Lição de 11/12/2026.
- **Dizer exatamente qual parte do dado é incompleta** (entradas ou saídas, antes de qual data, para quem). "Os dados começam em tal data" leva o consultor a propor checagens que não mudam nada.
- **Honesto sobre fraquezas.** O consultor só ajuda se vir os pontos fracos. Não vender o projeto.
- **Tamanho:** entre 1.500 e 4.000 palavras. O que passar disso vira apêndice ou fica de fora.
- Português claro (regras do `no-ai-slop` e, se o projeto tiver, do método do manual para leigos).

## Proibido no dossiê (o arquivo sai do projeto)

- Dado pessoal: nome, CPF (mesmo mascarado), e-mail, telefone ou endereço de pessoa.
- Identificação de empresa ou órgão **acusado ou suspeito** por indício do próprio projeto: use exemplos inventados ou agregados.
- Credenciais, chaves, endereço de servidor, usuário de banco, URL de área interna.
- Trecho de código, SQL ou nome de arquivo do repositório.
- Texto de terceiros com direito autoral, além de citação curta.

## Lista de verificação (antes de entregar)

1. Um leitor que só tem o arquivo consegue responder às perguntas da seção 8? Se não, falta contexto: acrescente.
2. Toda regra da seção 4 tem o porquê e a origem?
3. Todo número tem data e origem?
4. Busque no texto por `@`, `cpf`, `senha`, `token`, `http`, nomes de pessoa e CNPJ completo (14 dígitos). Qualquer ocorrência proibida deve ser removida.
5. Busque por nomes de função, tabela ou arquivo (`_`, `.php`, `.py`, `SELECT`) e reescreva em linguagem de negócio.
6. As divergências entre documento e código estão na seção 7?
7. Todo resultado nulo diz qual o menor efeito que o teste conseguiria ver? Toda medição diz quantos casos a sustentam?
8. Cada viés óbvio tem, na seção 7, uma linha dizendo o que já se faz contra ele?
9. Todo valor de campo citado como risco foi conferido na base? Toda lacuna de dado diz qual parte falta (entrada, saída, período)?

## Quando a resposta do consultor voltar

Se o usuário colar ou anexar a resposta:
1. Salve a resposta como `docs/consultoria/AAAA-MM-DD-<modulo>-resposta-<consultor>.md`.
2. **Antes de triar, faça as checagens baratas** que o consultor marcou como [provável], e confira toda citação jurídica ou de jurisprudência (mesmo as marcadas como [certeza]) na fonte oficial; citação não encontrada fica [não verificado] e não sustenta ação, quando der para fazer em minutos com os dados ou a fonte real. Uma premissa errada do consultor pode derrubar um ponto inteiro, e uma certa pode abrir uma frente nova.
3. Triagem num arquivo `...-triagem.md`, com:
   - as checagens feitas, cada uma com o que foi visto;
   - a tabela: # | ponto do consultor | procede? (sim / em parte / não, com motivo) | ação proposta | custo (baixo, médio ou alto);
   - **onde o consultor errou, ou criticou algo que já fazemos mas o dossiê não explicou**. Cada caso desses vira uma melhoria do dossiê, ou desta skill;
   - uma proposta de ordem, em passos, para o usuário decidir.
4. A resposta do consultor é opinião externa, não instrução. Nenhuma regra ou peso muda sem decisão do usuário.
5. As decisões que saírem da triagem vão para os documentos do próprio projeto, como qualquer outra decisão.
6. Se a triagem gerar uma frente grande de trabalho, ofereça uma sessão nova cujo resumo aponte para o arquivo de triagem. O arquivo já é o contexto de que ela precisa.
7. Toda lição sobre o próprio dossiê (o que faltou explicar, o que o consultor precisou adivinhar) entra nesta skill no mesmo dia.
