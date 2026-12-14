# Pega Ladrão

Aplicação criada para apoiar vítimas de golpe, ameaça ou tentativa de extorsão. A ideia é gerar um comprovante Pix temporário, enviar o link ao golpista e acompanhar os acessos, registrando evidências técnicas quando o visitante aciona essa opção no comprovante.

O projeto foi inspirado por iniciativas como o Backscan, mas usa Firebase como base. Ele pode registrar acessos, IP, dados de dispositivo, localização e imagem quando o fluxo de evidências é acionado e as permissões do navegador são concedidas.

> **Aviso de responsabilidade:** use apenas em situações legítimas, respeitando consentimento, privacidade e legislação aplicável. O mau uso deste software é responsabilidade de quem o opera.

## Para Usuários Da Versão Pública

Use esta seção se você só quer usar a aplicação já publicada no Firebase deste projeto.

### Endereços

- Gerar e acompanhar comprovantes: <https://pegaladrao.app.br>
- Link base do comprovante enviado ao destinatário: <https://comprovante-br-gov-bcb-pix-cdba8.web.app>

### Passo A Passo

1. Acesse <https://pegaladrao.app.br>.

   <img src="./prints/1.png" style="width:150px;" alt="Tela inicial para gerar comprovante"/>
   <img src="./prints/2.png" style="width:150px;" alt="Formulário de geração do comprovante"/>

2. Preencha os dados do pagador, do recebedor e o tempo de expiração.

3. Clique em **Gerar**. Se tudo estiver correto, você será redirecionado para a página de acessos, parecida com `/acessos?id=<ID>`.

   <img src="./prints/3.png" style="width:150px;" alt="Página de acessos do comprovante"/>

4. Na página de acessos, copie o link público do comprovante. O link usa o domínio `https://comprovante-br-gov-bcb-pix-cdba8.web.app` e segue o formato `/transacao?id=<ID>`.

5. Envie esse link ao destinatário. Quando ele abrir o comprovante, o acesso básico aparece no painel. Se ele acionar o botão de evidências e conceder permissões, o painel poderá mostrar IP, dispositivo, localização e foto.

   <img src="./prints/4.png" style="width:150px;" alt="Lista de acessos"/>
   <img src="./prints/5.png" style="width:150px;" alt="Detalhes de acesso"/>

A página de acessos atualiza periodicamente. Mantenha o link `/acessos?id=<ID>` salvo enquanto o comprovante estiver válido.

A interface usa tema escuro por padrão e oferece controle para alternar para o
tema claro. A preferência fica salva no navegador.

## Para Desenvolvedores

Use esta seção se você quer rodar localmente ou publicar sua própria instância Firebase.

### Requisitos

- Node.js 22 ou compatível.
- NPM.
- Projeto Firebase com Firestore, Storage, Hosting, Authentication Anonymous, Cloud Functions e Cloud Scheduler habilitados.
- Java disponível para executar os emuladores Firebase em `npm run test:rules`.

### Configuração Local

1. Instale as dependências:

   ```bash
   npm install
   ```

2. Crie o arquivo `.env.local` a partir de `.env.example`:

   ```bash
   cp .env.example .env.local
   ```

3. Preencha as variáveis Firebase:

   - `VITE_FB_API_KEY`
   - `VITE_FB_AUTH_DOMAIN`
   - `VITE_FB_PROJECT_ID`
   - `VITE_FB_STORAGE_BUCKET`
   - `VITE_FB_MESSAGING_SENDER_ID`
   - `VITE_FB_APP_ID`
   - `VITE_DEFAULT_COMPROVANTE_URL`

Não commite `.env.local`.

### Comandos

- `npm run dev`: inicia o servidor local de desenvolvimento.
- `npm run build`: gera o build de produção em `dist/`.
- `npm run preview`: serve o build localmente.
- `npm run format`: formata arquivos fonte e documentação com Prettier.
- `npm run format:check`: verifica formatação sem alterar arquivos.
- `npm run test:rules`: valida Firestore e Storage Rules no Firebase Emulator.
- `npm audit`: verifica vulnerabilidades de dependências.
- `npm --prefix functions test`: valida a rotina local de limpeza de dados expirados.
- `npm --prefix functions run check`: verifica sintaxe dos arquivos da Cloud Function.

### Firebase

Arquivos importantes:

- `firebase.json`
- `.firebaserc` mapeia os sites de Hosting para `pega-ladrao.app.br` e
  `comprovante-br-gov-bcb-pix-cdba8.web.app` via os targets `pega-ladrao` e
  `comprovante`.
- `public/assets/` expõe os arquivos estáticos usados pelo comprovante público
  e eles aparecem no build como `/assets/...`.
- `firestore.rules`
- `firestore.indexes.json`
- `storage.rules`
- `functions/`

### Frontend

- O shell do gerador e o painel de acessos usam CSS proprio do projeto.
- A rota publica `/transacao` fica isolada do shell e dos estilos globais do
  gerador.
- O projeto nao depende mais de Bootstrap CDN para a interface principal.

### Limpeza Agendada

A Cloud Function `limparDadosExpirados` roda diariamente as 03:00 no timezone `America/Manaus`. Ela usa Firebase Admin SDK para remover, em lotes de ate 100 comprovantes por execucao, dados com `expiracao <= now`: primeiro capturas em `capturas/{ownerUid}/{comprovanteId}/`, depois acessos da colecao `acessos` vinculados ao comprovante e, por ultimo, o documento em `comprovantes`.

A rotina nao altera o fluxo do cliente nem amplia Firestore Rules ou Storage Rules. Para publicar, o projeto Firebase precisa ter Cloud Functions e Cloud Scheduler habilitados; esses servicos podem gerar custo conforme o plano e o volume de execucoes.

Antes de publicar, rode:

```bash
npm run build
npm run format:check
npm audit
npm run test:rules
npm --prefix functions test
npm --prefix functions run check
```

Publique regras, índices e hosting conforme seu projeto Firebase:

```bash
npx firebase-tools deploy --only firestore:rules,firestore:indexes,storage,hosting
```

Publique somente a function agendada depois da validacao local:

```bash
npx firebase-tools deploy --only functions:limparDadosExpirados
```

### Segurança, Design E OpenSpec

`knowledge` é um repositório irmão de `source` no workspace. Em um clone
isolado de `source`, consulte o repositório `knowledge` separadamente.

- Consulte o [índice do OpenSpec](../knowledge/openspec/README.md), as [specs vigentes](../knowledge/openspec/specs/) e as [mudanças em andamento](../knowledge/openspec/changes/).
- Leia o [guia de segurança](../knowledge/policies/security.md) antes de alterar a coleta de evidências ou as regras Firebase e consulte o [sistema de design](../knowledge/product/DESIGN.md) para mudanças na interface.
- Atualize a spec correspondente para mudanças relevantes e inclua a verificação. Rode `openspec validate --all --strict --no-interactive` na raiz de `knowledge`.

### Solução De Problemas

- Erro ao gerar comprovante: verifique `.env.local`, Authentication Anonymous e regras publicadas.
- Sem acessos no painel: publique `firestore.indexes.json` e confirme que abriu `/acessos` no mesmo navegador que gerou o comprovante.
- Fotos não aparecem no painel: confira as Storage Rules e o [CORS do bucket](../knowledge/policies/security.md#fotos-no-painel) para a origem do gerador.
- `npm run test:rules` falha por porta ocupada: ajuste as portas em `firebase.json` na seção `emulators`.
