# Vendas-laudo-Case-study

﻿Senso Laudos — Landing page

Página de apresentação e vendas do **Senso Laudos**, plataforma de apoio à elaboração de laudos psicológicos e neuropsicológicos.

Este repositório contém a landing page, suas demonstrações visuais e a apresentação dos pacotes de créditos. A aplicação de elaboração de laudos é independente deste projeto.

Link: https://www.sensolaudos.com.br/

## Tecnologias

- Next.js 16 com Pages Router.
- React 19 e TypeScript em modo estrito.
- CSS global com variáveis de identidade visual e layouts responsivos.
- Fonte Manrope, carregada por `next/font/google`.
- Capturas do produto em `public/assets`.

As versões exatas das dependências estão em [package.json](package.json), com resolução registrada em `package-lock.json`.

## Executar localmente

Requisitos: Node.js **20.9 ou superior** e npm.

```bash
npm ci
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000).

Para usar outra porta:

```bash
npm run dev -- --port 3001
```

No PowerShell, caso a política de execução bloqueie os scripts `npm.ps1` ou `npx.ps1`, utilize `npm.cmd` e `npx.cmd` nos comandos correspondentes.

## Comandos

| Comando | Finalidade |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento. |
| `npm run build` | Gera o build de produção e verifica o TypeScript. |
| `npm start` | Executa o build de produção existente. |
| `npm run lint` | Executa o ESLint. |
| `npx tsc --noEmit` | Verifica os tipos sem emitir arquivos JavaScript. |

Para conferir a versão de produção localmente:

```bash
npm run build
npm start
```

A fonte Manrope é obtida pelo Next.js durante o build. Esse processo pode precisar de acesso à rede quando a fonte ainda não estiver em cache.

## Organização

```text
pages/
  _app.tsx                   # Fonte global e importação dos estilos
  index.tsx                  # Metadados e composição da landing page
public/
  assets/                    # Logo, mockup e capturas reais da plataforma
src/
  Components/
    Navbar/
    Hero/
    Benefits/
    ProductTour/
    HowItWorks/
    PsychologicalTests/
    AIWriting/
    ReportPreview/
    Personalization/
    DocumentLibrary/
    Pricing/
    PlanComparison/
    FAQ/
    FinalCTA/
    Footer/
    SectionTitle/            # Títulos compartilhados
    Screenshot/              # Imagens, enquadramento e ampliação
    PageMotion/              # Animações de entrada
    ui/                      # Ícones e outros componentes de interface
  data/
    senso.ts                 # Conteúdo comercial, pacotes, links e imagens
    workflow.ts              # Nove etapas e respectivas capturas
    aiExamples.ts            # Demonstrações do uso de IA
    personalization.ts       # Demonstrações de personalização
  styles/
    globals.css              # Identidade visual, componentes e responsividade
```

Cada seção possui sua própria pasta e arquivo `index.tsx`. O alias `@/` aponta para `src/`: por exemplo, `@/Components/Hero`.

## Conteúdo e demonstrações

A jornada da página apresenta o produto, seus benefícios, o fluxo de elaboração, os testes, o apoio à escrita com IA, o documento final, a personalização, a biblioteca e os pacotes.

As demonstrações incluem:

- Tour por áreas da plataforma.
- Seleção das nove etapas de elaboração.
- Duas capturas da anamnese e demonstração do resultado do FDT.
- Comparação visual antes e após o uso da IA.
- Capturas de modelos, fontes, cores, cabeçalho, rodapé e marca d’água.
- Ampliação das imagens em diálogo.
- FAQ expansível.

Os dados das capturas foram informados pelo proprietário como fictícios. Novas imagens devem manter essa condição e não expor informações reais de pacientes ou dados privados.

## Configuração de links

Crie um arquivo `.env.local` na raiz e preencha somente os valores reais disponíveis:

```dotenv
NEXT_PUBLIC_SITE_URL=
NEXT_PUBLIC_LOGIN_URL=
NEXT_PUBLIC_TERMS_URL=
NEXT_PUBLIC_PRIVACY_URL=
NEXT_PUBLIC_SUPPORT_EMAIL=

VERIFICACAO_URL=https://ai.sensolaudos.com.br/
VERIFICACAO_API_TOKEN=
```

| Variável | Uso |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | URL pública da landing page, canonical e metadados de compartilhamento. |
| `NEXT_PUBLIC_LOGIN_URL` | Destino de entrada na plataforma. |
| `NEXT_PUBLIC_TERMS_URL` | Termos de Uso. |
| `NEXT_PUBLIC_PRIVACY_URL` | Política de Privacidade. |
| `NEXT_PUBLIC_SUPPORT_EMAIL` | Endereço de suporte, exibido como link de e-mail. |
| `VERIFICACAO_URL` | URL do serviço de verificação do CRP (só no servidor). |
| `VERIFICACAO_API_TOKEN` | Token do serviço de verificação (só no servidor, nunca `NEXT_PUBLIC_`). |

As variáveis `NEXT_PUBLIC_*` são públicas e podem ser incluídas no JavaScript entregue ao navegador. Não coloque chaves privadas ou segredos nesses campos.

Reinicie o servidor de desenvolvimento após mudar as variáveis. Para produção, configure-as no ambiente de hospedagem antes de gerar um novo build.

## Fluxo de compra: verificação do CRP antes do checkout

Ao escolher um pacote na seção de planos, a pessoa vai para `/verificacao?plano=<id>`, preenche os dados profissionais (nome, CPF, Conselho Regional, número do CRP, celular opcional e e-mail) e o site confere o registro antes de abrir o checkout:

1. A página chama `POST /api/verificacao` (rota do próprio Next, em `pages/api/verificacao.ts`).
2. Essa rota chama o serviço `api-verificacao` (`VERIFICACAO_URL` + `VERIFICACAO_API_TOKEN`, só no servidor) e devolve ao navegador apenas o necessário: decisão, mensagem, dados mascarados e o comprovante assinado.
3. **Aprovado**: o resultado fica em `sessionStorage` e a pessoa é levada a `/checkout?plano=<id>`.
4. **Reprovado**: a página explica que não foi possível confirmar um CRP ativo e que a compra não pode prosseguir, com a opção de corrigir os dados ou consultar o site do CFP.
5. **Revisão manual**: a fonte oficial não pôde ser consultada ou o nome ficou em dúvida; a compra fica aguardando a equipe.

A página `/checkout` só abre com uma verificação aprovada para o mesmo plano nesta sessão; sem isso, volta para `/verificacao`. O pagamento ainda não está integrado: quando estiver, o servidor deve conferir o comprovante no serviço (`POST /api/verificacao/comprovante/validar`, com CPF e `pedidoId`) antes de cobrar e liberar os créditos.

Variáveis (ver `.env.example`): `VERIFICACAO_URL` (URL base da API que atende `POST /api/verificacao/checkout`) e `VERIFICACAO_API_TOKEN` (o mesmo do `.env` do serviço). Reinicie o `npm run dev` depois de alterá-las.

## Link individual do cadastro oficial do CFP

Para consultar o CFP pelo servidor da landing page, configure
`VERIFICACAO_CONSULTA_CFP_TOKEN` com o mesmo segredo de pelo menos 32 caracteres
na Vercel e no `api-verificacao`. Use um segredo diferente de
`VERIFICACAO_API_TOKEN` e publique o backend antes de ativar a variável na Vercel.
A rota da landing page envia ao backend apenas os registros que ela própria
obteve do CFP. Se a consulta na Vercel falhar, o backend tenta a consulta direta.

O formulário solicita o link do resultado individual no CFP, com ajuda recolhida em
“Como encontrar meu link?”. O cliente abre o cadastro oficial em outra aba, pesquisa
pelo próprio CRP ou CPF, abre seu resultado e copia a URL da barra do navegador.
O formato aceito é `https://cadastro.cfp.org.br/visualizar.html?profissional=CODIGO`.
Links HTTP gerados pelo próprio site são normalizados para HTTPS.

A rota Next valida o link e envia `linkOficialCfp` ao serviço. Este extrai apenas o
código e chama `/psi/buscarComCodigo` na API configurada do CFP, sem visitar o endereço
arbitrário informado, sem seguir redirecionamentos e sem reCAPTCHA neste fluxo.
A aprovação depende da resposta oficial e da correspondência entre CRP e nome.
Um link com código ausente, desconhecido ou de outro registro não libera a compra.

A implementação foi testada com respostas simuladas. Antes de publicar, é necessário
validar uma URL individual real: o CFP pode alterar ou restringir esse endpoint.
Falhas de acesso permanecem como revisão manual, nunca como declaração de inatividade.
O link e seu código não são persistidos no navegador nem enviados à IA.

## Integração anterior de reCAPTCHA (busca sem link)

O formulário atual usa o link individual e não carrega reCAPTCHA. O helper anterior
permanece disponível para uma eventual integração autorizada de busca sem link.

Para ativar, configure `NEXT_PUBLIC_CFP_RECAPTCHA_SITE_KEY` com uma chave autorizada
pelo CFP para o domínio da landing page e gere um novo build. A ação enviada é
`pesquisaProvisoria`, usada pelo formulário oficial. Não copie a chave do site do
CFP nem use uma chave própria esperando que a API aceite: as chaves são vinculadas
a domínios e à configuração do responsável pela validação. Essa autorização deve
ser obtida com o CFP antes da ativação e a aceitação deve ser testada de ponta a ponta.

Sem chave, o fluxo continua disponível e a falha de consulta leva à revisão manual.
Com chave configurada, falhas de carregamento ou geração do token permitem tentar
novamente, e a rota recusa requisições sem token. O reCAPTCHA v3 não mostra uma caixa
de seleção; sua execução ocorre ao clicar em “Verificar e continuar”.

## Pacotes e condições comerciais

Os pacotes estão centralizados em [src/data/senso.ts](src/data/senso.ts):

| Pacote | Créditos | Destaque |
| --- | --- | --- |
| Essencial | 1 | Elaboração de laudos. |
| Profissional | 3 | Recomendado; proposta de biblioteca e personalização completa. |
| Premium | 5 | Proposta de recursos do Profissional e gestão de contratos. |

Os preços permanecem como `null` e a página mostra “Preço a definir”. O botão de cada pacote leva à verificação do CRP e, se aprovada, ao checkout (ainda sem pagamento).

A diferenciação comercial de biblioteca, personalização e contratos depende da implementação e validação das permissões na plataforma principal. Os itens previstos são sinalizados na página.

Esta landing page não processa pagamentos, confirma transações ou concede créditos. Essas operações devem ser implementadas e validadas pela integração real do checkout e pelo backend responsável.

## Atualizar imagens

1. Adicione o arquivo a `public/assets/`.
2. Atualize a referência em `src/data/senso.ts`, `workflow.ts`, `aiExamples.ts` ou `personalization.ts`, conforme a demonstração.
3. Informe as dimensões reais do arquivo e um texto alternativo descritivo.
4. Confira a exibição em desktop, mobile e no diálogo de ampliação.

O componente `Screenshot` aceita `trimTop` e `trimBottom`, em pixels do arquivo original. Esses valores ajustam o enquadramento por CSS, sem alterar o arquivo de origem. Em `workflow.ts`, o mapa `sidebarBottom` define o fim da sidebar nas capturas que possuem espaço vazio inferior.

Atualmente, `Screenshot` utiliza `next/image` com qualidade 85 e tamanhos responsivos. A qualidade permitida pelo otimizador está configurada em `next.config.ts`. Ao substituir uma imagem, preserve a legibilidade de textos, tabelas e gráficos e confira o resultado ampliado.

## Identidade visual e acessibilidade

A identidade parte do verde `#1a9a94`, turquesa `#20b2aa` e cinza `#e0e0e0`. Os estilos e demais cores de apoio ficam centralizados em `src/styles/globals.css`.

Preserve a logo oficial, os estados de foco, a navegação por teclado, os nomes acessíveis dos controles e a preferência por movimento reduzido. As capturas devem manter proporções corretas e conteúdo técnico intacto.

O Senso Laudos apoia o profissional: a comunicação não deve prometer diagnósticos automáticos nem substituição do julgamento clínico. Cada botão de IA disponível nas abas pode ser utilizado uma vez por laudo, conforme as regras atuais do sistema.

## Verificação antes da publicação

- Executar TypeScript, ESLint e build de produção.
- Conferir navegação, seleção de capturas, ampliação, FAQ e layout mobile.
- Validar preços, condições comerciais e permissões dos pacotes.
- Configurar os destinos reais de login, checkout, suporte e documentos legais.
- Configurar a URL pública e conferir os metadados de compartilhamento.
- Revisar as capturas e confirmar que continuam livres de dados reais.

Não há script de testes automatizados configurado no `package.json`. As interações visuais precisam de verificação no navegador.

As instruções de desenvolvimento e os critérios comerciais completos estão em [AGENTS.md](AGENTS.md).


## Auditoria de cadastros


IP e localização aproximada são capturados pelo servidor, usando os cabeçalhos da Vercel apenas quando VERCEL=1. Em outras hospedagens o IP é o da conexão direta, sem confiar em X-Forwarded-For arbitrário. Não há consulta a serviços externos de geolocalização. A origem é evidência auxiliar, não prova de identidade.


Testes da integração: `npm run test:auditoria`. O build verifica os tipos; o runner usa o TypeScript já instalado, sem dependências adicionais.

## Documentos legais do site de vendas

Páginas públicas /termos e /privacidade, com versão em src/data/legal.ts, sumário responsivo, links no rodapé e acesso pelo formulário sem perder os campos preenchidos. Os documentos descrevem o fluxo atual de consulta ao CFP, apoio de IA, auditoria de origem e suporte; não substituem os documentos da aplicação principal nem registram novo aceite no perfil.


