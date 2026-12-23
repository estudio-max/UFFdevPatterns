# UFFdevPatterns

![UFFDevPatterns — método de desenvolvimento com IA: entender, documentar, implementar e validar. Fanara Labs.](uffdevpatterns-banner.svg)

Plugin do Claude Code (e skill de agente) com o padrão de trabalho usado nos projetos: **entender e documentar antes de mexer, provar com teste e pipeline depois de mexer.**

Reúne duas disciplinas que só funcionam juntas:

1. **Documentação e planejamento incremental** — diagnóstico do estado real do projeto, `REQUIREMENTS.md`, `ARCHITECTURE.md`, `STEPS.md` sempre vivos, e implementação em fases com critérios de conclusão.
2. **Testes, segurança e CI/CD** — camadas de teste (unitário, integração, regressão, mutação, comportamento, segurança, fumaça, ponta a ponta), análise estática, quality gate e pipeline local e de CI.

## Conteúdo

| Arquivo | Papel |
|---|---|
| `.claude-plugin/` | Manifesto do plugin e do marketplace |
| `skills/uffdevpatterns/SKILL.md` | Ordem de trabalho, gates inegociáveis e regras de preservação |
| `skills/uffdevpatterns/referencias/documentacao.md` | Checklists do diagnóstico, dos três documentos e das fases |
| `skills/uffdevpatterns/referencias/qualidade.md` | Camadas de teste, quality gate, pipeline e verificação final |
| `skills/dossie-consultor/SKILL.md` | Dossiê de um módulo para consultor externo (pessoa ou outra IA): regras de negócio sem código, formato de resposta pedido ao consultor e triagem da resposta |

## Instalação

### Claude Code, como plugin (recomendado)

```
/plugin marketplace add estudio-max/UFFdevPatterns
/plugin install uffdevpatterns@estudio-max
```

Atualiza com `/plugin marketplace update estudio-max`. No plugin, a skill aparece como `uffdevpatterns:uffdevpatterns`.

### Claude Code, como skill avulsa

```bash
git clone https://github.com/estudio-max/UFFdevPatterns /tmp/uffdevpatterns
cp -r /tmp/uffdevpatterns/skills/uffdevpatterns ~/.claude/skills/
```

Em `~/.claude/skills/` vale para todos os projetos; em `.claude/skills/` dentro do repositório, só para ele. Quem clonou o repositório inteiro em `~/.claude/skills/uffdevpatterns` antes da versão de plugin deve trocar pela instalação acima: o `SKILL.md` saiu da raiz.

### Codex

Clone o repositório e aponte para a skill no `~/.codex/AGENTS.md` (ou no `AGENTS.md` do projeto):

```markdown
Siga a skill UFFdevPatterns: leia `<onde clonou>/skills/uffdevpatterns/SKILL.md` antes de mexer no projeto,
ao planejar fases, ao mexer em testes ou CI, e antes de declarar tarefa concluída.
```

O conteúdo é markdown puro — serve a qualquer agente que leia arquivo.

O nome da pasta e o campo `name` do frontmatter precisam ficar em minúsculas — é o formato que o carregador de skills aceita.

## Uso

A skill entra sozinha ao iniciar ou retomar um projeto, antes de funcionalidade nova ou mudança estrutural, ao planejar fases, ao escrever ou corrigir testes, ao configurar lint/tipagem/análise estática, ao montar pipeline e antes de declarar qualquer tarefa concluída. Também dá para chamar direto:

```
/uffdevpatterns            (skill avulsa)
/uffdevpatterns:uffdevpatterns   (plugin)
```

### Modelos de IA especializados

Em todo novo projeto, e na retomada sem decisão registrada, a skill pesquisa e sugere modelos treinados para o tema antes do plano. Compara alternativas e pergunta se o desenvolvedor quer aprofundar a avaliação e testar algum. A adoção é opcional: sem opção adequada, o projeto segue normalmente.

### Dossiê para consultor externo

Quando um módulo fica complexo e vale ouvir outro olhar (uma pessoa experiente ou outra IA, como Kimi ou DeepSeek), peça no chat:

```
execute a skill dossie-consultor <módulo>
/uffdevpatterns:dossie-consultor <módulo>   (plugin)
```

A sessão gera `docs/consultoria/AAAA-MM-DD-<módulo>.md`: contexto do projeto em uma página, dados, regras de negócio numeradas, medições com incerteza, decisões descartadas, fraquezas conhecidas e perguntas ao consultor. Não leva código nem dado pessoal. Quando a resposta voltar, cole-a no chat: a skill salva, faz as checagens baratas e tria ponto a ponto (procede? ação, custo). Nenhuma regra muda sem decisão sua.

## Licença

MIT.
