# Clínica Agente IA — MVP do agente de WhatsApp para clínica odontológica

Sistema próprio, pronto para abrir no VS Code: site/painel da clínica,
chat de demonstração do agente, agenda de consultas, integração preparada
com Supabase (banco de dados), webhook da WhatsApp Cloud API (Meta) e
ponto de integração com IA para transcrever áudios.

**Ele roda sem nenhuma chave e sem gastar nada** em modo demonstração local.
As contas e chaves só entram quando você for ligar o WhatsApp de verdade.

---

## Como rodar no seu computador (demonstração)

### 1. Descompactar (se você recebeu o ZIP)

1. Baixe o arquivo `clinica-agente-ia.zip`.
2. Clique com o botão direito nele e escolha **Extrair tudo** (Windows)
   ou dê dois cliques (Mac).
3. Guarde a pasta extraída num lugar fácil, por exemplo `Documentos`.

### 2. Abrir no VS Code

1. Instale o [VS Code](https://code.visualstudio.com/) se ainda não tiver.
2. Abra o VS Code → **Arquivo → Abrir Pasta** → selecione a pasta
   `clinica-agente-ia` extraída.
3. Abra o terminal do VS Code em **Terminal → Novo Terminal**.
   Todos os comandos abaixo são digitados nesse terminal, dentro da pasta.

### 3. Instalar e rodar

Pré-requisito: [Node.js](https://nodejs.org/) versão 18 ou mais nova
(baixe a versão LTS e instale clicando em "avançar").

```bash
npm install
npm run dev
```

Depois abra no navegador: **http://localhost:3000**

Você vai ver o painel com o chat de demonstração. Teste assim:
digite `estou com dor de dente forte`, escolha um horário nos botões,
informe nome e telefone e veja a consulta cair na agenda ao lado.
Tem botão de modo claro/escuro no topo.

Para rodar os testes da lógica do agente:

```bash
npm test
```

Para parar o servidor: `Ctrl + C` no terminal.

> Na demonstração, os agendamentos ficam só na memória do servidor:
> reiniciou o `npm run dev`, a agenda zera. É de propósito — banco de
> verdade é o Supabase, explicado abaixo.

---

## O que tem dentro do projeto

```
clinica-agente-ia/
├── app/
│   ├── page.js                  # site/painel + chat de demonstração
│   ├── globals.css              # visual azul clínico, claro/escuro
│   └── api/
│       ├── agent/route.js       # API do chat de demonstração
│       ├── appointments/route.js# lista de consultas + status
│       └── whatsapp/webhook/route.js  # webhook da Meta (GET + POST)
├── lib/
│   ├── agent.js                 # cérebro: urgência, horários, confirmação
│   ├── store.js                 # memória da demo local
│   ├── supabase.js              # banco (com fallback para a demo)
│   ├── whatsapp.js              # envio pela Graph API da Meta
│   └── ai.js                    # transcrição de áudio (opcional)
├── supabase/schema.sql          # tabelas do banco, prontas para colar
├── tests/agent.test.mjs         # testes da lógica (npm test)
├── .env.example                 # modelo das chaves (copiar p/ .env.local)
└── README.md                    # este arquivo
```

---

## O que falta fazer manualmente (o que eu não consigo fazer sozinho)

Tudo abaixo depende de **você criar contas com seus dados e colar as
chaves**. Nenhum código resolve isso por você, e ninguém deve pedir suas
senhas: você mesmo cria as contas e copia as chaves para o arquivo
`.env.local` (que nunca deve ser enviado para ninguém nem para o Git).

Faça nesta ordem. Os passos 1 a 3 são gratuitos; os custos de operação
(WhatsApp/IA) são por uso, centavos por atendimento, e só começam
quando houver paciente de verdade.

### Passo 1 — Criar o banco no Supabase (grátis)

1. Acesse [supabase.com](https://supabase.com) e crie uma conta
   (pode entrar com o GitHub ou e-mail).
2. Clique em **New project**, dê um nome (ex.: `clinica-agente-ia`),
   crie uma senha forte para o banco e guarde-a. Escolha a região
   mais perto do Brasil se aparecer a opção (ex.: São Paulo).
3. Espere o projeto terminar de criar (1–2 minutos).
4. No menu da esquerda, abra **SQL Editor → New query**.
5. Abra o arquivo `supabase/schema.sql` deste projeto, copie **tudo**,
   cole no editor e clique em **Run**. Deve aparecer "Success".
   Isso cria as tabelas: clínicas, profissionais, pacientes,
   consultas, conversas e mensagens, já com segurança (RLS) ligada.
6. Vá em **Settings → API** e copie três coisas:
   - **Project URL** → vai em `NEXT_PUBLIC_SUPABASE_URL`
   - **anon public key** → vai em `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - **service_role key** (secreta!) → vai em `SUPABASE_SERVICE_ROLE_KEY`

### Passo 2 — Preencher as chaves no projeto

1. Na pasta do projeto, copie o arquivo `.env.example` e renomeie a
   cópia para `.env.local`.
2. Cole as chaves do Supabase nos campos correspondentes.
3. Reinicie o `npm run dev`. No painel, o selo "Supabase" deve mudar
   de "demo local" para "conectado", e os agendamentos passam a ficar
   salvos no banco de verdade (confira em Supabase → Table Editor →
   appointments).

> A chave `service_role` é secreta de verdade: ela ignora a segurança
> do banco. Nunca cole ela em site público, print ou mensagem.

### Passo 3 — Publicar o site na Vercel (grátis para começar)

O WhatsApp precisa de um endereço público (https) para entregar as
mensagens — por isso publicar vem antes de ligar o WhatsApp.

1. Crie uma conta em [vercel.com](https://vercel.com).
2. O caminho mais simples é pelo GitHub: crie uma conta no
   [github.com](https://github.com), crie um repositório **privado**,
   envie esta pasta para ele (o VS Code tem o botão de publicar no
   GitHub na aba de controle de código-fonte).
3. Na Vercel, clique em **Add New → Project**, importe o repositório
   e clique em **Deploy** (não precisa mudar nenhuma configuração:
   ela reconhece Next.js sozinha).
4. Em **Settings → Environment Variables** do projeto na Vercel,
   cadastre as mesmas variáveis do seu `.env.local`
   (Supabase, WhatsApp e IA). Sem isso, o site publicado roda em
   modo demo.
5. Faça um novo deploy depois de cadastrar as variáveis.
6. Guarde o endereço publicado, ex.:
   `https://clinica-agente-ia.vercel.app`.
   Seu webhook será esse endereço + `/api/whatsapp/webhook`.

Domínio próprio (ex.: `agente.suaempresa.com.br`) é opcional e pago;
dá para ligar depois em Vercel → Settings → Domains.

### Passo 4 — Criar o app na Meta e o número de WhatsApp Business

Este é o passo mais burocrático. Faça com calma, com os dados da
clínica cliente (o número é dela, não seu):

1. Acesse [developers.facebook.com](https://developers.facebook.com)
   e crie uma conta de desenvolvedor.
2. Crie um app do tipo **Empresa/Business** e adicione o produto
   **WhatsApp** a ele.
3. No painel do WhatsApp do app, a Meta dá um **número de teste**
   gratuito para você experimentar antes de usar número real.
   Anote o **Phone number ID** desse número.
4. Para produção, cadastre um **número dedicado da clínica**
   (um chip/número que não esteja em uso no aplicativo WhatsApp
   comum nem no WhatsApp Business do celular — ao entrar na API,
   ele sai do aplicativo). Siga a verificação por SMS/ligação.
5. Cadastre uma forma de pagamento na conta do WhatsApp Business
   (a Meta cobra por mensagem entregue; as primeiras 1.000
   mensagens de atendimento do mês são gratuitas por número).
6. Gere o **token permanente**: em Configurações da empresa
   (Business Settings) → Usuários do sistema, crie um usuário do
   sistema, dê acesso ao app e à conta do WhatsApp e gere um token
   sem expiração com as permissões de mensagens do WhatsApp.
   O token temporário do painel de teste dura só 24h — não use ele
   em produção.
7. Preencha no `.env.local` **e** na Vercel:
   - `WHATSAPP_TOKEN` = token permanente
   - `WHATSAPP_PHONE_NUMBER_ID` = ID do número (não é o telefone)
   - `WHATSAPP_VERIFY_TOKEN` = uma senha inventada por você
     (qualquer texto; você vai colar a mesma no passo 5)

### Passo 5 — Configurar o webhook na Meta

1. No painel do app da Meta, abra **WhatsApp → Configuração**
   (Configuration) e clique em editar o **Webhook**.
2. **Callback URL:** `https://SEU-ENDERECO-DA-VERCEL/api/whatsapp/webhook`
3. **Verify token:** exatamente o mesmo texto que você colocou em
   `WHATSAPP_VERIFY_TOKEN`.
4. Clique em **Verificar e salvar**. Se der erro, confira se o site
   está publicado, se as variáveis estão na Vercel e se você fez um
   novo deploy depois de cadastrá-las.
5. Ainda nessa tela, assine o campo **messages** (é ele que faz a
   Meta entregar cada mensagem recebida no seu servidor).

### Passo 6 — Testar com número real (o seu celular)

1. Do seu celular, mande uma mensagem para o número de teste ou da
   clínica: `estou com dor de dente forte`.
2. O agente deve responder oferecendo horários. Escolha um, informe
   nome e telefone e confirme.
3. Confira a consulta no painel do site e na tabela `appointments`
   do Supabase.
4. Teste também mandar um **áudio**. Sem chave de IA, o agente pede
   para repetir por texto. Com `OPENAI_API_KEY` preenchida
   (crie em [platform.openai.com](https://platform.openai.com),
   pagando por uso), ele transcreve o áudio e agenda a partir dele.
5. Só depois desse teste passar é que o número vai para os
   pacientes da clínica.

### Passo 7 — Formalização, depois do primeiro cliente

Não gaste com isso antes de validar. Com a entrada da implantação
do primeiro cliente na mão:

1. **CNPJ:** desenvolvimento de software não entra no MEI; o formato
   certo é microempresa no Simples Nacional. Um contador online
   abre e cuida do mensal por um valor acessível — peça orçamento
   antes de fechar.
2. **Nota fiscal:** com o CNPJ, você emite NFS-e da implantação e de
   cada mensalidade (pelo emissor nacional ou automático no gateway).
3. **Gateway de pagamento:** crie conta num gateway de recorrência
   (ex.: Asaas) no CNPJ, para cobrar implantação e mensalidade no
   Pix/boleto/cartão com lembrete automático de vencimento.
4. **Contrato:** formalize com cada clínica (plano, limites,
   cancelamento, LGPD dos dados dos pacientes e o aviso de que o
   agente agenda e orienta, mas não substitui avaliação clínica).
   Assinatura digital resolve, sem papel.
5. **LGPD na prática:** combine com a clínica quem acessa os dados,
   por quanto tempo guardar conversas e como apagar a pedido do
   paciente. Os dados de saúde são sensíveis: trate o banco e as
   chaves com esse cuidado desde o primeiro cliente.

---

## Problemas comuns

- **"npm: command not found"** → o Node.js não está instalado.
  Instale a versão LTS em [nodejs.org](https://nodejs.org/) e reabra
  o terminal do VS Code.
- **Porta 3000 ocupada** → já tem um servidor rodando. Pare com
  `Ctrl + C` ou rode `npm run dev -- -p 3001`.
- **Webhook não verifica na Meta** → endereço ou verify token
  diferentes entre a Meta e a Vercel, ou deploy antigo sem as
  variáveis. Confira e faça novo deploy.
- **Agente não responde no WhatsApp** → confira se assinou o campo
  `messages`, se o token é o permanente (o de teste expira em 24h)
  e os logs em Vercel → seu projeto → Logs.
- **Painel diz "demo local"** → faltam as variáveis do Supabase no
  `.env.local` (local) ou na Vercel (publicado), ou o servidor não
  foi reiniciado depois de preencher.

## O que este MVP ainda não faz (próximas evoluções)

- Lembrete automático um dia antes da consulta (precisa de uma
  tarefa agendada chamando a API do WhatsApp com template aprovado).
- Login da clínica no painel e agenda por profissional.
- Remarcação/cancelamento completos pelo paciente.
- Várias clínicas no mesmo sistema com isolamento total de dados.
- Cobrança integrada ao gateway dentro do painel.
