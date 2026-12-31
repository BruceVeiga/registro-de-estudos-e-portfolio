# Registro de estudos e portfólio para famílias

**Um app para a família registrar o ensino em casa em menos de um minuto e gerar o portfólio em PDF.** Feito para famílias homeschoolers no Brasil, com uma regra no centro: o tutor vê só o que um tutor deve ver. Hoje em uso pela minha família.

Feito para usar no celular e no computador: no celular, é instalado na tela inicial como um aplicativo; no computador, ganha menu fixo e telas para lançar vários dias de uma vez.

> Este repositório é só a **apresentação** do projeto. O código e as telas são privados.

| | |
|---|---|
| **25** telas | do registro rápido ao portfólio, no celular e no computador |
| **39** migrações de banco | PostgreSQL, com 45 tabelas e acesso por família no próprio banco |
| **609** testes do app | todos passando |
| **473** conferências de acesso no banco | em 37 grupos, rodadas num banco descartável a cada envio |
| **1.397** habilidades da BNCC | carregadas do PDF oficial do MEC, com o importador testado |
| **206** envios de código | no ramo principal, cada parte testada antes de entrar |

**Tecnologias:** React 18, TypeScript, Vite, app instalável (PWA), Supabase (PostgreSQL e login), Cloudflare Pages com funções no servidor, Cloudflare R2 para arquivos, jsPDF, Vitest e Testing Library.

## Mapa do processo

```mermaid
flowchart LR
    F["Foto primeiro<br/>câmera abre na hora"] --> R["Registro<br/>matéria, filho, tempo"]
    R --> B["BNCC<br/>sugestões por regra"]
    R --> M["Materiais e apostilas"]
    R --> H["Histórico por filho"]
    A["Aulas fixas e metas"] --> S["Semana"] --> H
    H --> P["Portfólio em PDF<br/>por filho e período"]
    H --> T["Relatório trimestral"]
    G["Gastos"] --> PG["Previsão de custos"]
```

## As partes do sistema

```mermaid
flowchart LR
    U1["Responsável<br/>pai, mãe e outros"] --> P1["Tudo da família"]
    U2["Tutor<br/>por matéria"] --> P2["Só as matérias dele<br/>e os alunos dele"]
    U3["Criança"] --> P3["Espaço da criança<br/>aberto por um responsável"]
    P1 & P2 & P3 --> RLS["Regras no banco<br/>por família e por matéria"]
    RLS --> DB[("Banco")]
    RLS --> AR["Fotos e arquivos<br/>mesma regra"]
```

## O que ele faz

| Área | O que resolve |
|---|---|
| Registro rápido | Abre a câmera primeiro. Vários filhos num registro viram uma atividade para cada um. Funciona sem internet e envia depois. |
| Família e tutores | Entrada só por convite, com o papel definido no convite. Responsável vê tudo; tutor, só as matérias e os alunos dele. |
| BNCC | Códigos para vincular à mão, com sugestões por regra (ano, componente e palavras do registro), sem IA. Mapa da BNCC e próximo assunto. |
| Materiais | Apostilas comprimidas no celular e guardadas uma vez só por conteúdo, com limite de espaço por família. |
| Semana | Aulas fixas, metas, lançamento de vários dias, resumo da semana sem IA e checklists para imprimir. |
| Portfólio | PDF do filho e do período escolhidos, com prévia antes de gerar, mais relatório trimestral e certificados. |
| Gastos | Desligado até a família ligar. Gastos fixos, previsão do ano e relatório em PDF. |
| Lixeira | Registro excluído fica 20 dias recuperável antes de sumir de vez. |
| Exportação | Tudo da família num ZIP. |

## O que roda sem ninguém abrir o app

| Quando | O que acontece | O que sobra para a pessoa |
|---|---|---|
| Toda madrugada | Copia o banco e os arquivos para outro provedor e guarda as 14 últimas cópias. | Nada; se falhar, chega um e-mail |
| Todo dia | Limpeza: apaga de vez o que passou do prazo da lixeira e dos pedidos de exclusão. | Nada |
| Quando sai versão nova | O app instalado recarrega sozinho. | Nada |

## Como os dados se ligam

Tudo pertence a uma família. É o que impede uma família de ver a outra.

```mermaid
flowchart LR
    FA(("Família")) --> ME["Membros<br/>responsável ou tutor"]
    FA --> FI["Filhos"]
    FA --> MA["Matérias"]
    FI & MA --> AT["Atividades"]
    AT --> FO["Fotos e anexos"]
    AT --> BN["Vínculo com a BNCC"]
    ME -->|tutor| MA
    AT --> PO["Portfólio"]
```

## Um fluxo passo a passo: o convite do tutor

```mermaid
flowchart LR
    R["Responsável convida<br/>e escolhe matérias e alunos"] --> C["Convite vale 3 dias"]
    C -->|novo convite| X["O anterior deixa de valer"]
    C --> E{"Conta com esse<br/>e-mail confirmado?"}
    E -->|não| N["Recusado"]
    E -->|sim| T["Entra como tutor<br/>com o papel do convite"]
```

- **Tutor vê o nome e a etapa dos alunos dele.** Nunca a data de nascimento, outros filhos ou os gastos da família.
- **Tutor registra e edita, mas não apaga.** Ele pede a exclusão, e um responsável aprova. Isso vale também por chamada direta ao banco.
- **Recuperar a senha não diz se o e-mail tem conta.** A resposta é a mesma nos dois casos.

## Estrutura

```mermaid
flowchart LR
    U["Celular e computador<br/>app instalável"] --> WEB["Telas<br/>React + TypeScript"]
    WEB -->|login| DB[("Supabase<br/>PostgreSQL com regras<br/>por família")]
    WEB --> FN["Funções no servidor<br/>Cloudflare Pages"]
    FN -->|confere com o login da pessoa| DB
    FN --> R2["Arquivos<br/>Cloudflare R2"]
    BK["Cópia diária"] --> OUT["Outro provedor"]
    DB --> BK
    R2 --> BK
```

## Problemas reais e como resolvi

### O tutor não pode ver a data de nascimento da criança
**Decisão:** A tabela de filhos só é lida direto por responsável. O tutor recebe a lista por uma função que devolve nome e etapa, e só dos alunos dele.

**Resultado:** A regra vale para qualquer caminho, inclusive chamada direta à API com a chave pública.

### Internet que cai no meio do envio duplicava o registro
**Decisão:** O id do registro nasce no aparelho, antes do envio. O mesmo id de novo devolve o que já foi gravado ou termina o que ficou pendente.

**Resultado:** Reenviar a fila nunca duplica, e sessão vencida pede login sem perder o que estava na fila.

### Foto que falha deixava a atividade pela metade
**Decisão:** A atividade fica "pendente" enquanto as fotos sobem. Se o envio falha, ela é desfeita inteira.

**Resultado:** Registro gravado não some nem fica pela metade.

### A mesma apostila em duas famílias não pode revelar nada
**Decisão:** O arquivo é guardado pelo conteúdo, uma vez só, e a resposta do servidor é igual exista ele ou não. Quem baixa é decidido pelo banco com o login da pessoa.

**Resultado:** Economiza espaço sem dizer a uma família o que a outra tem.

### Plano grátis do banco não tem backup
**Decisão:** Cópia diária do banco e dos arquivos para outro provedor, com 14 cópias guardadas. A restauração roda num banco descartável a cada envio de código.

**Resultado:** A volta está provada, não só a cópia.

### O app instalado mostrava a tela antiga
**Decisão:** Ao sair versão nova, o app recarrega sozinho.

**Resultado:** Ninguém fica usando uma versão que o banco já não espera. Um teste confere que a versão do banco e a do app andam juntas.

## Qualidade e segurança

- **Fatias aprovadas uma a uma.** Cada parte foi especificada, construída e testada separada antes de entrar no ramo principal.
- **Regras de acesso testadas no banco.** As 473 conferências tentam ler e gravar como cada papel e como outra família, e falham se algo abrir para quem não devia.
- **Verificação em todo envio.** Lint, testes do app, build, auditoria das dependências, regras do banco, restauração de backup e o importador da BNCC.
- **Segurança da conta.** A pessoa vê os aparelhos conectados, sai de todos de uma vez e recebe aviso de acesso novo.
- **Atualização de segurança das dependências.** Um robô do GitHub propõe só as correções de segurança.

## Estado atual

- **Uso interno da família.** O app está no ar e é usado em casa.
- **A assinatura existe com um gateway de pagamento de teste.** Nada é cobrado.
- **Antes de abrir para outras famílias:** revisão jurídica (LGPD e dados de crianças), e-mail próprio para convites e senha esquecida, plano pago do banco e o gateway de pagamento de verdade.

<details>
<summary>Como os números foram contados</summary>

- **25 telas:** componentes de tela do app.
- **39 migrações e 45 tabelas:** arquivos de migração e tabelas criadas no banco.
- **609 testes:** da última verificação do ramo principal.
- **473 conferências em 37 grupos:** verificações de acesso do banco na mesma execução.
- **206 envios:** commits no ramo principal.

</details>

## Sobre o código

O código é privado, porque guarda dados de crianças e o app ainda não abriu para outras famílias. Mostro o app funcionando e explico as decisões em conversa.
