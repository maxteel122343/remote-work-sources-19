# Guia Mestre para Especificar e Construir Aplicativos com IA

**Objetivo:** servir como referencia reutilizavel para planejar, especificar e construir novos aplicativos com AI Studio ou outra ferramenta de desenvolvimento assistido por IA.

**Este guia nao substitui a especificacao de cada produto.** Ele define o processo, os campos que precisam ser decididos e um prompt mestre preenchivel. Cada aplicativo deve ter sua propria especificacao funcional, criterios de aceite e inventario de integracoes.

Para o CareerHub, a especificacao funcional especifica e [ESPECIFICACAO_V1_CAREERHUB.md](./ESPECIFICACAO_V1_CAREERHUB.md).

---

## 1. Como reutilizar este guia

Para cada novo aplicativo:

1. Se ainda houver apenas uma ideia, use o prompt gerador da secao 3.0 para criar um primeiro rascunho da especificacao; revise e aprove as decisoes de produto.
2. Salve a especificacao aprovada em um novo arquivo, por exemplo `ESPECIFICACAO_V1_NOME_DO_APP.md`.
3. Inspecione o repositorio de codigo e os repositorios de referencia antes de definir o que ja existe.
4. Correlacione requisitos, dados e telas com arquivos/componentes reais do repositorio.
5. Feche os bloqueios tecnicos e de produto antes de declarar funcionalidades como prontas.
6. Copie e personalize o prompt mestre da secao 10; envie-o junto com a especificacao e o repositorio acessivel.
7. Cadastre secrets somente no mecanismo seguro da plataforma de execucao. Nunca inclua valores secretos no prompt, Markdown, `.env` versionado ou resposta final.

### Ciclo recomendado em duas passadas

Este processo reaproveita um repositorio-base do GitHub e reduz retrabalho sem presumir que a primeira geracao ficara pronta:

1. **Preparar o ponto de partida:** confirme licenca, stack, estado, testes e componentes do repositorio. Trabalhe em uma branch de funcionalidade ou fork; nao use `main`/`master` como area de experimentacao. Envie a especificacao do produto, este guia e os assets aprovados.
2. **Passada 1 — AI Studio:** solicite auditoria e plano primeiro. Depois de aprovar o plano, solicite a implementacao conforme a especificacao. Exija matriz de requisitos, arquivos alterados, bloqueios e resultados reais dos testes.
3. **Revisao local — VS Code/Copilot:** obtenha as alteracoes na branch de trabalho, leia o diff e rode os testes/build. Use Copilot Code Review para apontar problemas e Copilot no VS Code para corrigir itens concretos. Nao aceite uma revisao como prova de que o app funciona; valide com os comandos e fluxos reais.
4. **Passada 2 — correcoes direcionadas:** envie ao agente uma lista objetiva de criterios ainda falhando, defeitos observados e logs relevantes sem credenciais/dados pessoais. Peca para corrigir somente essas lacunas, preservar o restante e executar novamente os testes afetados.
5. **Fechamento:** revise o diff final, migrations, configuracao, secrets por nome, seguranca, builds e criterios de aceite. Se ainda houver falhas, registre-as e continue iterando; duas passadas sao uma meta de processo, nao permissao para declarar pronto com defeitos conhecidos.

**Coordenacao entre ferramentas:** nunca deixe AI Studio e Copilot editar simultaneamente a mesma branch/worktree. Termine uma rodada, sincronize e inspecione as mudancas, depois passe o controle para a outra ferramenta. Prefira commits pequenos ou checkpoints, sem incluir secrets.

**Uso de repositorio-base:** reutilize somente codigo cuja funcao, licenca e compatibilidade foram verificadas. Um template ou app existente pode acelerar a estrutura, mas nao comprova que as regras, seguranca ou experiencia do novo produto estejam atendidas.

### Fontes de verdade

Manter esta hierarquia para evitar contradicoes:

1. **Especificacao do aplicativo:** escopo, jornadas, regras, telas e aceite do produto.
2. **Repositorio existente:** evidencia do que ja foi implementado, dependencias, convencoes e comandos reais.
3. **Migrations e configuracao versionada:** fonte reproduzivel da persistencia e das regras de acesso.
4. **Configuracao segura do ambiente:** valores de secrets e credenciais; nunca copiar seus valores para a documentacao.
5. **Mockups e assets aprovados:** referencias visuais, nao substitutos de comportamento funcional.

Se duas fontes divergirem, registrar a divergencia e pedir decisao antes de fazer uma mudanca que possa perder dados ou alterar o escopo.

---

## 2. Ficha inicial do aplicativo

Preencher antes de pedir a implementacao:

| Campo | Definicao |
|---|---|
| Nome do produto | `[NOME]` |
| Problema que resolve | `[PROBLEMA ESPECIFICO]` |
| Publico principal | `[USUARIO E CONTEXTO]` |
| Promessa do produto | `[VALOR REALISTA E VERIFICAVEL]` |
| Acao principal do usuario | `[TAREFA CENTRAL]` |
| Idioma e mercado inicial | `[IDIOMA, PAIS/REGIAO]` |
| Plataformas | `[ANDROID, WEB, IOS, OUTRAS]` |
| Repositorio de implementacao | `[URL/NOME OU CAMINHO]` |
| Repositorios de referencia/dados | `[LISTA; IDENTIFICAR O PAPEL DE CADA UM]` |
| Mockups/assets aprovados | `[PASTA E ARQUIVOS; OU NENHUM]` |
| Backend/banco atual | `[EXISTENTE, SUPABASE, OUTRO OU A DEFINIR]` |
| Provedor de IA | `[NAO PRECISA, CLOUDFLARE OU OUTRO; A VALIDAR]` |
| Modelo de receita | `[GRATUITO, ASSINATURA, B2B, OUTRO OU NAO DEFINIDO]` |
| Destino de publicacao | `[PLAY STORE, WEB HOSTING, DISTRIBUICAO INTERNA, OUTRO OU A DEFINIR]` |
| Fora do escopo | `[FUNCOES QUE NAO DEVEM SER CRIADAS]` |

### Regra de escopo

Escolher uma tarefa central e a menor jornada que entrega valor real. Nao combinar produtos independentes, nao criar funcionalidades apenas porque um repositorio relacionado existe e nao prometer resultados que o aplicativo nao controla.

---

## 3. Modelo de especificacao funcional por aplicativo

Criar um arquivo especifico do produto com estas secoes, adaptando ou removendo o que nao se aplicar.

### 3.0 Prompt para gerar a especificacao a partir de uma ideia

Usar este prompt antes do prompt de implementacao quando o produto ainda estiver no nivel de ideia. Anexar o repositorio e assets se ja existirem. A saida e um rascunho para revisao humana, nao autorizacao automatica para mudar o repositorio.

```text
Ajude-me a transformar a ideia abaixo em uma especificacao de produto V1 clara o suficiente para outra IA construir o aplicativo sem generalizar.

IDEIA: [DESCRICAO]
USUARIO E PROBLEMA: [SE CONHECIDOS]
REPOSITORIO-BASE: [URL/CHECKOUT OU AINDA NAO DEFINIDO]
PLATAFORMAS: [ANDROID/WEB/OUTRAS OU A VALIDAR]
BACKEND/IA PREFERIDOS: [SUPABASE/CLOUDFLARE/EXISTENTE/INDEFINIDO]
ASSETS/MOCKUPS DISPONIVEIS: [PASTA E ARQUIVOS OU NENHUM]
RESTRICOES: [PRAZO, CUSTO, IDIOMA, PRIVACIDADE, FORA DE ESCOPO]

NAO ESCREVA CODIGO NESTA ETAPA.
Se o repositorio estiver disponivel, faca uma auditoria somente de leitura: stack, telas, componentes,
servicos, banco, APIs, testes e convencoes. Nao altere arquivos, nao leia/imprima valores de .env
ou secrets e nao presuma que datasets/repositorios de referencia sao codigo executavel ou dados atuais.

Produza um rascunho de especificacao com:
1. Problema, publico, promessa mensuravel, tarefa principal e limites da V1.
2. Jornadas completas: primeiro acesso, fluxo principal, erro/vazio, cancelamento e resultado final.
3. Requisitos funcionais e regras de negocio; separar fato, decisao assumida e pergunta em aberto.
4. Plataformas e navegacao; inventario de telas com objetivo, entrada, acoes, validacoes e estados.
5. Um prompt individual de mockup para cada tela/estado visual necessario, pronto para copiar no Grok.
   Manter identidade visual consistente; tratar Grok como gerador manual de referencias, nao como API
   do produto, salvo se a ideia pedir explicitamente geracao de imagens para usuarios finais.
6. Componentes existentes a reutilizar, com caminho/evidencia; lacunas que exigiriam construir.
7. Arquitetura e integracoes recomendadas, incluindo Supabase (Auth/Postgres/RLS/Storage/migrations)
   quando houver conta ou persistencia e Cloudflare Workers AI somente se houver tarefa de IA.
8. Inventario de APIs e variaveis de ambiente: nomes, finalidade, onde sao usadas e se publicas/secretas,
   baseado em evidencia no repositorio. Nunca mostre valores de secrets; marque nomes desconhecidos
   como pendentes de auditoria em vez de inventar.
9. Modelo conceitual de dados, privacidade/consentimento, autorizacao, retencao e exclusao.
10. Criterios de aceite e testes ponta a ponta para Android/Web e integracoes aplicaveis.
11. Dependencias, riscos, custos/limites conhecidos, bloqueios e decisoes que precisam da minha aprovacao.
12. Um prompt de implementacao preenchido com os caminhos reais e as decisoes aprovadas, baseado
    no prompt mestre deste guia.

Use requisitos verificaveis, mantenha o escopo pequeno e nao prometa que o app pode fazer algo sem
evidencia de API, permissao, dados, credenciais e capacidade da plataforma. Entregue a especificacao
como rascunho para eu revisar; nao implemente antes da aprovacao.
```

### 3.1 Objetivo, promessa e limites

- Que problema concreto resolve?
- Para quem?
- O que a pessoa consegue concluir ao final da jornada?
- O que o produto nao promete?
- O que esta incluido na primeira versao?
- O que esta explicitamente fora dela?
- Quais decisoes continuam dependentes da auditoria do repositorio ou de um provedor externo?

### 3.2 Usuarios, necessidades e cenarios

Para cada perfil principal, descrever:

- contexto, objetivo e dificuldade;
- dados que a pessoa fornece;
- restricoes de acesso, idioma, dispositivo ou conectividade;
- criterios para considerar a jornada util;
- riscos de uma recomendacao incorreta.

Nao usar personas genericas como substituto de requisitos verificaveis.

### 3.3 Jornada completa do usuario

Descrever a jornada do primeiro acesso ate a conclusao ou interrupcao:

1. Como a pessoa descobre e inicia o produto.
2. Se pode explorar como visitante e em que momento precisa criar conta.
3. Como funcionam cadastro, verificacao de email, login, recuperacao de acesso, sessao, logout e exclusao de conta nas plataformas previstas.
4. Quais dados sao pedidos, por que e se podem ser pulados.
5. Qual acao principal ela executa.
6. Como ve, corrige ou confirma o resultado.
7. Como salva, compartilha, exporta ou acompanha o resultado, se aplicavel.
8. O que acontece em caso de erro, ausencia de dados, cancelamento ou falta de resposta externa.
9. Qual proximo passo util e oferecido, sem obrigar a pessoa.
10. Como a pessoa controla, exporta ou exclui seus dados.

Para cada etapa, definir o valor para a pessoa, a evidencia usada, os estados de falha e o comportamento sem conta, se houver.

### 3.4 Escopo e regras de negocio

Documentar:

- operacoes permitidas para cada tipo de usuario;
- estados e transicoes validas;
- regras de validacao e limites;
- origem e confiabilidade dos dados;
- quando uma acao requer confirmacao;
- como tratar dados ausentes, expirados, duplicados ou conflitantes;
- acoes irreversiveis e requisitos de confirmacao;
- operacoes que nunca devem ser automatizadas.

### 3.5 Navegacao e inventario de telas

Definir a navegacao principal antes de desenhar componentes. Evitar criar novas abas para cada capacidade.

Para cada tela, registrar:

- nome e objetivo;
- como a pessoa chega e sai;
- dados e permissoes necessarios;
- componentes e acoes;
- validacoes e mensagens;
- estados: inicial, carregando, vazio, sucesso, erro, offline, sem permissao e dados desconhecidos;
- responsividade, acessibilidade e comportamento em cada plataforma;
- criterios de aceite observaveis.

### 3.6 Privacidade, seguranca e confianca

Especificar:

- quais dados pessoais sao coletados e para que;
- consentimento e revogacao;
- retencao, exportacao e exclusao;
- quem pode ler e alterar cada dado;
- protecao de documentos, imagens, mensagens e dados de terceiros;
- dados que nunca podem aparecer em logs ou analytics;
- tratamento de conteudo externo como dado nao confiavel;
- limites para IA e revisao humana antes de alterar dados.

### 3.7 Criterios de aceite

Cada criterio deve poder ser comprovado por uma acao ou teste. Preferir formulacoes como:

- "Dado X, quando a pessoa fizer Y, entao o sistema mostra Z."
- "Um usuario nao consegue ler ou modificar registros de outro usuario."
- "Quando a integracao falha, nao ha mensagem nem estado que indique sucesso."

Evitar criterios vagos como "funciona bem", "inteligente", "bonito" ou "completo".

---

## 4. Plataformas: Android e Web

Usar esta matriz como padrao inicial; ajustar somente se o produto exigir outras plataformas:

| Alvo | Requisito minimo | Validacao |
|---|---|---|
| Android | Aplicativo instalavel, navegacao e interacoes adequadas ao sistema | Build instalavel; teste em emulador ou dispositivo; voltar, teclado, areas seguras e selecao de arquivos |
| Web | Aplicacao navegavel em mobile e desktop | Build/start; teste em navegador mobile e desktop, teclado, foco e rotas |
| Sincronizacao | Se houver conta/dados persistidos, o mesmo usuario ve os dados nos alvos suportados | Criar ou atualizar em um alvo e confirmar no outro |

Regras:

- Nao declarar uma pagina responsiva, PWA ou WebView como aplicativo Android instalavel sem cumprir o formato solicitado e sem informar a limitacao.
- Nao prometer paridade total antes de verificar a stack e os limites das ferramentas.
- Identificar componentes compartilhaveis e comportamento que precisa ser nativo/adaptado.
- Se um alvo nao puder ser produzido, reportar a evidencia, o que foi concluido e a menor alternativa. Nao apresentar mockup ou link quebrado como entrega.

---

## 5. Integracoes e arquitetura

### 5.1 Auditoria antes da escolha

Antes de escolher tecnologia ou adicionar dependencia:

- ler manifests, estrutura, rotas, autenticacao, banco, componentes, testes e CI;
- identificar codigo reutilizavel, servicos existentes e convencoes;
- verificar licencas, termos e permissao dos datasets/fontes externas;
- comparar o que o repositorio ja faz com cada requisito;
- documentar decisoes com evidencia;
- nao criar um app paralelo nem duplicar sistemas existentes sem justificativa.

### 5.2 Supabase — padrao recomendado quando ha conta ou persistencia

Usar Supabase se for adequado ao repositorio e ao produto. Caso ja exista backend confiavel, comparar custos de migracao e justificar a escolha antes de substitui-lo.

Quando escolhido, especificar e implementar:

- **PostgreSQL:** entidades, relacoes, constraints, indices e estados.
- **Auth:** metodos de login, verificacao, recuperacao e exclusao de conta conforme os fluxos do produto.
- **Row Level Security (RLS):** politicas por tabela e testes de isolamento entre usuarios.
- **Storage:** buckets privados para arquivos pessoais, policies, limites, URLs assinadas e exclusao.
- **Edge Functions/backend:** tarefas que exigem secrets, validacao ou acesso privilegiado.
- **Migrations SQL:** schema, policies, triggers e configuracao reproduzivel, versionada e revisada.
- **Setup:** `SUPABASE_SETUP.md` ou documento equivalente com pre-requisitos, ordem das migrations, variaveis necessarias e verificacao em ambiente de teste.
- **Contingencia manual:** apontar migrations exatas e ordem para copiar/executar em projeto de teste; SQL versionado e a unica fonte de verdade.

#### Cadastro, login e perfil persistido

Quando o app exige conta ou salva dados pessoais, especificar e implementar:

- cadastro e login pelos metodos aprovados para o produto; nao armazenar senha em tabelas proprias nem em logs;
- verificacao/confirmacao de email, reenvio de verificacao, recuperacao de senha, renovacao de sessao e logout, conforme suportado e habilitado;
- mensagens para email invalido, senha incorreta, conta nao confirmada, sessao expirada, limite de tentativas e falha de rede, sem revelar se um email existe quando isso criar risco de enumeracao;
- permitir explorar como visitante se a especificacao assim determinar; ao pedir login para salvar, explicar o motivo e preservar a acao em andamento quando for seguro;
- relacionar perfil e dados privados ao identificador autenticado do Supabase (`auth.uid()`), com chave estrangeira/relacao consistente, politicas RLS e teste de propriedade;
- definir quais dados ficam no Auth e quais ficam em tabelas de perfil do produto; nunca duplicar senha ou token em `profiles`;
- ao excluir a conta, definir o que acontece com perfil, arquivos, candidaturas, preferencias e dados que precisam de retencao legal, e confirmar a acao antes de executar;
- testar cadastro, confirmacao, login, sessao expirada, recuperacao, logout, exclusao e sincronizacao entre Android e Web, se ambos estiverem no escopo.

Nao:

- colocar `service_role` ou token privilegiado no cliente;
- aplicar SQL destrutivo em projeto existente sem autorizacao e preflight;
- usar dados falsos como se fossem dados reais;
- confiar somente em controles de interface para proteger dados;
- deixar tabelas com dados pessoais sem RLS e teste de autorizacao.

### 5.3 IA — opcional e com limites

Incluir IA somente se ela resolver uma tarefa definida do produto. Para cada uso, especificar:

- entrada minima necessaria;
- formato de saida esperado;
- fontes/contexto usados;
- modelo/provedor e disponibilidade a validar;
- consentimento e retencao;
- comportamento em timeout, erro, resposta vazia ou formato invalido;
- quais sugestoes exigem confirmacao;
- o que a IA esta proibida de inferir ou decidir.

Se Cloudflare Workers AI for escolhido:

- validar modelo, idiomas, limites, custos e disponibilidade antes de selecionar;
- chamar pelo backend/Worker/Edge Function, nunca expor token no navegador ou aplicativo;
- validar a estrutura da resposta no servidor;
- nao usar Workers AI para afirmar fatos que dependem de fonte externa sem verificacao;
- nao registrar prompts ou dados pessoais nos logs por padrao.

Se outro provedor for escolhido, documentar o equivalente sem manter dependencias de dois provedores sem necessidade.

### 5.4 Integracoes externas e dados

Para cada API, fonte ou servico, registrar:

| Integracao/fonte | Finalidade | Dados enviados/recebidos | Permissao/termos | Atualizacao/limite | Fallback/erro |
|---|---|---|---|---|---|
| `[NOME]` | `[USO]` | `[MINIMO NECESSARIO]` | `[EVIDENCIA/PENDENTE]` | `[LIMITE]` | `[COMPORTAMENTO]` |

Nunca presumir que URL acessivel significa permissao de coleta, disponibilidade ou verdade atual. Sem evidencia, mostrar dado desconhecido ou indisponibilidade.

### 5.5 Prompts de mockup para gerar imagens no Grok

Para cada app, o trabalho de especificacao deve produzir prompts de imagem prontos para copiar e colar no Grok (ou ferramenta visual escolhida). O Grok e usado nesta etapa para gerar mockups estaticos; isso nao significa que o aplicativo chamara a API do Grok.

Entregaveis da etapa visual:

1. Inventario das telas que precisam de mockup, priorizadas pela jornada principal.
2. Um prompt individual por tela e por formato relevante (por exemplo, Android e Web), com identidade visual consistente entre todos.
3. Prompts para estados que mudam significativamente a experiencia: vazio, carregando, erro e sucesso, quando forem necessarios como referencia.
4. Lista de nomes de arquivo desejados, plataforma, dimensao/aspect ratio e convencao para marcar imagens aprovadas/arquivadas.
5. Revisao humana dos mockups gerados; somente imagens aprovadas entram como referencia para implementacao.

Para cada prompt, definir: nome e objetivo da tela, usuario/contexto, plataforma e formato, hierarquia visual, componentes reais previstos, identidade visual, idioma e rotulos exatos, estado representado e elementos proibidos. Gerar uma tela por imagem, sem colagens ou varios dispositivos, evitar texto pequeno/ilegivel e nao apresentar como funcional algo que a especificacao nao inclui.

O prompt de imagem deve dizer que a imagem e somente referencia visual: o app sera implementado com componentes reais e texto acessivel, nao como uma imagem clicavel ou texto rasterizado. Gerar manualmente no Grok nao exige API key de xAI no app. So listar uma chave xAI se um requisito separado determinar que usuarios finais vao gerar imagens dentro do produto por API.

Prompt-base para gerar um mockup visual:

```text
Crie um mockup de alta fidelidade para a tela [NOME DA TELA] do aplicativo [NOME DO APP].
Plataforma e formato: [ANDROID/WEB], [RESOLUCAO OU ASPECT RATIO].
Objetivo da tela: [TAREFA PRINCIPAL DO USUARIO].
Usuario/contexto: [CONTEXTO].
Hierarquia: [ELEMENTO PRINCIPAL], [ACOES PRINCIPAIS], [INFORMACAO SECUNDARIA].
Componentes visuais: [NAVEGACAO, CARDS, BOTOES, CAMPOS, FILTROS ETC.].
Identidade visual: [CORES, TIPOGRAFIA, CANTOS, ESPACAMENTO E REFERENCIAS].
Idioma e texto: [IDIOMA E ROTULOS EXATOS OU REGRAS PARA TEXTO].
Estado representado: [INICIAL/CARREGANDO/VAZIO/SUCESSO/ERRO].
Restricoes: mostrar somente esta tela; nao incluir telas coladas, molduras de varios dispositivos,
logos inventados, dados pessoais reais, botoes fora do escopo ou elementos que parecam funcionais
mas nao existam na especificacao. O mockup e referencia visual, nao implementacao do aplicativo.
```

Manter um inventario de assets:

| Arquivo | Tela/plataforma | Origem/ferramenta | Prompt/versao | Estado | Aprovado para uso? |
|---|---|---|---|---|---|
| `[NOME_DO_ARQUIVO]` | `[TELA E ALVO]` | `[GROK/MANUAL/OUTRO]` | `[CAMINHO OU ID]` | `[RASCUNHO/APROVADO/ARQUIVADO]` | `[SIM/NAO]` |

---

## 6. Inventario de secrets e configuracao

O documento do produto deve listar apenas nomes e finalidade das variaveis, nunca valores.

| Variavel (nome final apos auditoria) | Servico | Tipo | Obrigatoria? | Onde configurar | Exposicao permitida |
|---|---|---|---|---|---|
| `SUPABASE_URL` ou equivalente | Supabase | Configuracao | Se Supabase for usado | Ambiente indicado pelo repositorio | Cliente pode usar |
| `SUPABASE_ANON_KEY` / publishable key ou equivalente | Supabase | Chave publica do projeto | Se Supabase for usado | Ambiente indicado pelo repositorio | Cliente pode usar com RLS correta |
| `SUPABASE_SERVICE_ROLE_KEY` ou equivalente | Supabase | Secret privilegiado | Somente se a arquitetura backend precisar | Secret manager/backend | Nunca no cliente |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare | Identificador/configuracao | Se Workers AI for usado | Ambiente backend | Preferir backend |
| `CLOUDFLARE_API_TOKEN` | Cloudflare | Secret | Se Workers AI/API exigir | Secret manager/backend | Nunca no cliente |
| `CLOUDFLARE_AI_MODEL` | Cloudflare | Configuracao, nao necessariamente secret | Se Workers AI for usado | Configuracao backend | Nao contem credencial |
| `[PROVIDER_API_KEY]` | `[PROVEDOR EXTERNO]` | Secret | Somente se integracao estiver aprovada | Secret manager/backend | Nunca no cliente |
| `[OAUTH_CLIENT_ID/SECRET]` | `[PROVEDOR DE LOGIN]` | Configuracao/secret conforme provedor | Opcional | Console do provedor e ambiente seguro | Secret nunca no cliente |

Regras para gerar a lista final:

1. Confirmar cada variavel apos inspecionar o repositorio, framework, provedores e fluxo de execucao.
2. Remover as linhas que nao se aplicam; nao pedir secrets "por precaucao".
3. Distinguir chaves publicas de secrets privilegiados. Uma chave publica nao substitui RLS.
4. Informar nome exato, servico, finalidade, ambiente e onde configurar.
5. Nunca pedir para a pessoa colar valores no prompt, no chat ou em arquivo versionado.
6. Criar/atualizar `.env.example` somente com nomes e valores ficticios explicitamente marcados como exemplo; nunca incluir valores reais.
7. Para desenvolvimento local, explicar como configurar `.env` nao versionado. Para producao, usar o secret manager da plataforma.
8. Se um segredo ja tiver sido exposto ou commitado, orientar revogacao/rotacao; nao reproduzir o valor.
9. Inventariar as integracoes e nomes de variaveis ja usados pelo repositorio-base, conferindo codigo/configuracao e `.env.example`; nao abrir nem imprimir valores de `.env` ou de outros arquivos de secrets.
10. Preservar secrets e integracoes que o app realmente usa; identificar quais sao obrigatorios, opcionais, obsoletos ou ainda sem uso comprovado. Nao trocar nomes nem pedir credenciais novas sem justificativa.
11. Para Grok usado apenas manualmente para gerar mockups, nao pedir nem configurar secret de API xAI.

---

## 7. Correlacao entre requisitos e repositorio

O agente deve produzir uma matriz antes de implementar:

| ID/requisito | Evidencia no repositorio | Estado | Acao | Componentes/dados afetados | Dependencias/secrets | Teste de aceite |
|---|---|---|---|---|---|---|
| `[SEC/TELA/REGRA]` | `[CAMINHOS E SIMBOLOS REAIS]` | Existe / Parcial / Ausente / Bloqueado / N/A | Reutilizar / Adaptar / Criar / Remover do escopo | `[LISTA]` | `[LISTA OU NENHUMA]` | `[TESTE]` |

Regras de correlacao:

- Toda capacidade declarada existente deve apontar para evidencia real, nao apenas nome de pasta ou README.
- Diferenciar implementacao de produto, biblioteca, dataset, lista de fontes e material de referencia.
- Para componentes, registrar nome/localizacao, props/contratos relevantes, reutilizacao e lacunas.
- Para cada requisito sem evidencia, classificar como ausente ou bloqueado; nao inventar funcionalidade.
- Para fonte de dados, classificar tipo, licenca, ultima atualizacao, qualidade, permissao e se ha registros atuais.
- Preservar mudancas locais; nunca sobrescrever ou apagar alteracoes preexistentes.
- Nao executar comandos destrutivos nem migrations de producao sem autorizacao explicita.

### Inventario de componentes de interface

| Tela/fluxo | Componente existente | Caminho/evidencia | Reutilizar/adaptar/criar | Dados/acoes | Estado acessivel | Teste |
|---|---|---|---|---|---|---|
| `[TELA]` | `[NOME OU AUSENTE]` | `[CAMINHO]` | `[DECISAO]` | `[CONTRATO]` | `[ESTADOS]` | `[TESTE]` |

O agente deve reaproveitar design system, componentes, validacoes, hooks, servicos e convencoes existentes quando adequados. Criar novo componente apenas quando nao houver equivalente ou a diferenca funcional justificar.

---

## 8. Estrategia de qualidade e testes

### Testes minimos a decidir por produto

- unitarios para regras e validacoes;
- integracao para banco, RLS, armazenamento e APIs;
- fluxo de interface para jornadas essenciais;
- paridade/sincronizacao entre plataformas, quando aplicavel;
- estados de rede, timeout, resposta invalida, sem dados e permissao negada;
- acessibilidade e navegacao por teclado;
- privacidade, exclusao e controle de acesso;
- build instalavel Android e build/execucao Web se ambos forem escopo.

### Metricas

Definir metricas ligadas ao valor e qualidade:

- conclusao da tarefa principal;
- tempo/esforco ate o resultado util;
- erros e abandonos por etapa;
- confiabilidade/atualidade das fontes, quando aplicavel;
- uso voluntario e utilidade percebida;
- privacidade, exclusao e falhas de acesso.

Nao usar uma metrica de vaidade como prova de sucesso. Nao coletar texto pessoal, secrets ou conteudo integral de conversas em analytics. Definir metas depois de uma linha de base, salvo limite critico de seguranca/confiabilidade.

### Prontidao para publicacao e operacao

Antes de publicar ou entregar para usuarios reais, registrar conforme aplicavel:

- ambientes de desenvolvimento, teste/staging e producao, sem compartilhar secrets entre eles;
- destino, processo de build e responsavel pela publicacao;
- URLs/domains, redirect URLs de Auth, CORS e configuracoes permitidas por ambiente;
- migrations aplicadas e verificadas em ambiente de teste antes de producao;
- estrategia de backup/recuperacao para dados persistidos e arquivos;
- logs/monitoramento sem secrets ou conteudo pessoal, alertas de falha e procedimento de suporte;
- politica de privacidade, termos, consentimentos e contato de suporte;
- verificacao final de permissoes, secrets, dependencias, licencas e links externos.

Nao executar deploy, publicar em loja, aplicar migration em producao ou realizar acao faturavel sem autorizacao explicita. Se deploy nao fizer parte da tarefa, deixar o procedimento documentado sem simular publicacao.

---

## 9. Checklist de prontidao antes de enviar ao Studio

### Produto

- [ ] Problema, publico, promessa e acao principal estao definidos.
- [ ] Limites da V1 e fora de escopo estao explicitos.
- [ ] Jornada cobre sucesso, erro, cancelamento, ausencia de dados e proximo passo.
- [ ] Cada tela tem objetivo, acoes, estados e criterios de aceite.
- [ ] Regras de IA e dados externos estao claras, se aplicavel.

### Repositorio e assets

- [ ] Repositorio correto esta anexado/conectado e acessivel a ferramenta.
- [ ] Repositorios de referencia estao identificados como codigo, dados ou documentacao.
- [ ] Mockups/assets aprovados estao listados com nomes corretos.
- [ ] Pastas de assets arquivados/rejeitados estao identificadas como nao usar.
- [ ] A ferramenta recebeu instrucao para auditar antes de alterar arquivos.

### Tecnologia e integracoes

- [ ] Alvos (Android/Web/ outros) estao claros e ha criterio de entrega verificavel.
- [ ] Backend/banco foi escolhido com evidencia ou marcado como decisao pendente.
- [ ] Supabase tem requisitos de Auth, schema, RLS, Storage e migrations, se aplicavel.
- [ ] Fluxos de cadastro/login/recuperacao/logout e persistencia do perfil estao especificados e testados, se houver conta.
- [ ] Provedor de IA e fontes externas estao validados ou marcados como bloqueios.
- [ ] Ha um prompt de Grok por tela/estado visual necessario; os mockups resultantes foram revisados e aprovados.
- [ ] Integracoes e secrets existentes foram inventariados no repositorio-base por nome, finalidade e uso; nenhum valor foi lido, exibido ou copiado.
- [ ] Lista de secrets finais tem nomes exatos apos auditoria e nao contem valores.
- [ ] Nenhum botao, integracao ou dado de demonstracao sera apresentado como funcional/real.

### Entrega

- [ ] Criterios de aceite e testes cobrem a jornada ponta a ponta.
- [ ] A ferramenta deve reportar comandos executados e resultados reais.
- [ ] Bloqueios, dependencias do usuario e funcionalidades nao concluidas devem ser listados.
- [ ] Nenhum segredo, migration de producao ou acao destrutiva e autorizada pelo simples fato de estar no prompt.
- [ ] Ambiente de teste/producao, destino de publicacao e limites de deploy estao definidos se a entrega inclui publicacao.

---

## 10. Prompt mestre reutilizavel

Preencher os campos entre colchetes. Anexar/conectar o repositorio e os assets antes de enviar. Remover as integracoes nao utilizadas.

```text
Voce vai trabalhar no repositorio existente de [NOME DO APP].

FONTES E ESCOPO
- Leia a especificacao completa: [CAMINHO_DO_ARQUIVO_DE_ESPECIFICACAO].
- Use este guia como referencia de processo: GUIA_MESTRE_ESTRUTURACAO_E_PROMPT_APPS.md.
- Repositorio de implementacao: [REPOSITORIO/CHECKOUT].
- Repositorios de dados/referencia: [LISTA OU "NENHUM"].
- Assets/mockups aprovados: [PASTA E ARQUIVOS OU "NENHUM"].
- Mockups a gerar: [TELAS E PROMPTS; GROK MANUAL / OUTRA FERRAMENTA / NENHUM].
- Arquivo/lista de prompts para Grok: [CAMINHO OU AINDA A CRIAR].
- Alvos: [ANDROID INSTALAVEL, WEB RESPONSIVA MOBILE/DESKTOP, OUTROS].
- Backend: [SUPABASE / EXISTENTE / OUTRO / A VALIDAR].
- Autenticacao e conta: [SUPABASE AUTH / EXISTENTE / SEM CONTA; METODOS E FLUXOS].
- Provedor de IA: [NAO NECESSARIO / CLOUDFLARE WORKERS AI / OUTRO / A VALIDAR].
- Nao amplie o escopo alem da especificacao do produto.

FASE 1 — AUDITORIA SEM ALTERAR ARQUIVOS
1. Inspecione branch/worktree, manifests, stack, estrutura, rotas, componentes, design system, autenticacao, persistencia, migrations, APIs, assets, testes, CI e documentacao.
2. Preserve todo trabalho preexistente. Nao sobrescreva alteracoes locais, nao execute reset/clean/drop nem outra operacao destrutiva.
3. Nao procure, imprima, copie ou exponha valores de secrets. Pode identificar nomes de variaveis ja referenciados sem revelar valores.
4. Diferencie codigo executavel, componentes, dados, repositorios de referencia, job boards/listas e documentacao. Verifique licencas, termos, permissao, atualizacao e qualidade antes de usar fontes externas.
5. Monte uma matriz de correlacao: cada requisito da especificacao, evidencia/caminho/simbolo, estado (existe/parcial/ausente/bloqueado/N/A), decisao (reutilizar/adaptar/criar), dependencias, componente afetado e teste de aceite.
6. Inventarie componentes de UI e servicos existentes; prefira reutilizar os que atendem ao requisito sem comprometer acessibilidade ou comportamento.
7. Inventarie mockups e imagens existentes por tela, identifique arquivos aprovados/rejeitados e liste telas que ainda precisam de mockup. Produza um prompt de Grok por tela/estado visual solicitado, com estilo consistente e rotulos conforme a especificacao. Grok e ferramenta de geracao de referencia visual, nao dependencia do app, salvo requisito explicito em contrario.
8. Inventarie integracoes/API e nomes de variaveis referenciados no repositorio-base e em `.env.example`. Registre finalidade, local de uso, obrigatoriedade e se e chave publica ou secret. Nunca leia/imprima valores de `.env`, secrets ou credenciais.
9. Se houver conta, mapeie cadastro, verificacao, login, recuperacao, sessao, logout, exclusao, persistencia do perfil e RLS por tabela; identifique componentes/servicos existentes e testes de cada fluxo.
10. Registre bloqueios tecnicos, de acesso, dados, plataforma, licenca, custo ou credenciais. Nunca invente implementacao, fonte, sucesso ou segredo para contornar um bloqueio.

FASE 2 — PLANO E GATE DE APROVACAO
Antes de editar:
1. Apresente a matriz de auditoria, arquitetura recomendada com justificativa, telas/servicos a reutilizar ou criar, migrations, integracoes, testes e riscos.
2. Apresente os nomes EXATOS das variaveis existentes e necessarias, finalidade, servico, se sao publicas ou secretas, evidencia de uso no repositorio e onde configura-las. Nao solicite nem mostre valores no chat. Remova variaveis sem uso comprovado; nao descarte as usadas sem plano de migracao. Grok manual para mockups nao exige `XAI_API_KEY`.
3. Identifique se Android instalavel e Web executavel sao viaveis com a stack e ferramentas disponiveis. Nao substitua Android por WebView/PWA sem aprovacao.
4. Aguarde minha aprovacao explicita do plano antes de alterar arquivos. Se a ferramenta nao permitir pausa, nao avance para implementacao; entregue a auditoria e o plano.
5. Se o produto tiver um bloqueio nao essencial, explique o impacto e prossiga somente apos aprovacao do escopo reduzido. Nao represente a parte bloqueada como concluida.

FASE 3 — IMPLEMENTACAO APOS APROVACAO
1. Implemente a especificacao nos padroes e na stack existentes. Nao crie um app paralelo nem duplique componentes/servicos sem justificativa.
2. Construa as jornadas completas, estados de carregamento/vazio/erro/offline/permissao e interacoes reais. Nao deixe botoes falsos, dados ficticios sem identificacao ou telas apenas decorativas.
3. Implemente os alvos aprovados. Para Android, produza build instalavel quando suportado; para Web, valide mobile e desktop. Se algum alvo nao puder ser entregue, reporte claramente.
4. Se usar Supabase: versionar schema e policies em migrations; configurar Auth, RLS e Storage privado conforme a especificacao; testar isolamento entre usuarios; gerar/atualizar SUPABASE_SETUP.md com ordem exata das migrations e contingencia para ambiente de teste. SQL versionado e a fonte de verdade. Nunca colocar service_role no cliente.
5. Se usar Cloudflare Workers AI: verificar modelo e suporte antes de configurar; chamar pelo backend/Worker/Edge Function; manter token no secret manager; validar saida; implementar estados de erro; nao inventar fatos.
6. Para cada servico externo, usar somente credenciais no mecanismo seguro do ambiente. Nao adicionar valores reais a codigo, Markdown, logs, screenshots, commits ou .env versionado. Atualizar .env.example apenas com nomes e placeholders claramente ficticios.
7. Respeitar consentimento, minimizacao, exclusao e politicas de dados definidas. Nao incluir conteudo pessoal em logs ou analytics.
8. Implementar apenas funcionalidades previstas. Quando um requisito for impossivel, registrar o bloqueio e uma alternativa aprovada em vez de simular sucesso.

FASE 4 — VALIDACAO
1. Execute os testes existentes e os testes dos criterios de aceite da jornada principal.
2. Execute lint, type-check, build e testes para cada alvo, conforme comandos reais do repositorio.
3. Se houver conta, teste cadastro, verificacao de email, login, sessao/expiracao, recuperacao de acesso, logout, exclusao e persistencia/sincronizacao do perfil. Teste tambem autorizacao/RLS, isolamento entre usuarios, erros de integracao, dados vazios, consentimento e exclusao de dados/arquivos quando aplicavel.
4. Nao reportar sucesso de comando que falhou, nao ocultar erros e nao afirmar teste que nao foi executado.
5. Corrija problemas introduzidos pela implementacao; preserve e reporte falhas preexistentes separadamente.
6. Se esta for a passada 1, deixe claro que e uma candidata a revisao e liste os criterios que precisam de validacao local.
7. Se esta for a passada 2, trabalhe somente nos defeitos e criterios pendentes fornecidos; compare o diff antes/depois e rode novamente os testes relacionados. Nao reescreva o app inteiro para corrigir uma falha localizada.

ENTREGA FINAL
Reporte:
- arquivos e componentes reutilizados/criados/alterados;
- matriz de requisitos atendidos, parciais e bloqueados;
- migrations e instrucoes de setup criadas/alteradas, se aplicavel;
- nomes das variaveis existentes/necessarias, finalidade, evidencia e onde configurar, sem valores;
- prompts de imagem produzidos, telas cobertas e mockups aprovados/pendentes;
- comandos executados e resultados reais;
- testes Android/Web realizados e limitacoes de ambiente;
- trabalho restante, riscos e decisoes que exigem aprovacao.
Identifique se o trabalho corresponde a passada 1 ou 2. Nunca chame de concluido um requisito que nao foi verificado.
```

---

## 11. Entregaveis recomendados por projeto

Gerar somente os arquivos necessarios e respeitar a estrutura existente. Nao duplicar documentacao que ja cumpra a mesma funcao.

- Especificacao funcional do aplicativo, incluindo criterios de aceite.
- Matriz de correlacao entre requisito e repositorio.
- Aplicativo funcional nos alvos aprovados.
- Testes alinhados aos criterios de aceite.
- Migrations versionadas e policies, se o projeto usar banco/migrations.
- `SUPABASE_SETUP.md` ou guia equivalente, se Supabase for usado.
- `.env.example` sem secrets reais, se convencao do repositorio exigir.
- Instrucoes de execucao/build/teste conforme os comandos reais do projeto.
- Lista de limitacoes, dependencias externas e configuracoes pendentes.

---

## 12. Relacao com a especificacao do CareerHub

Este arquivo e um **guia geral**. Ele nao muda nem substitui decisoes especificas do CareerHub.

Para construir o CareerHub, enviar em conjunto:

1. [ESPECIFICACAO_V1_CAREERHUB.md](./ESPECIFICACAO_V1_CAREERHUB.md) — requisitos, UX e criterios de aceite do produto.
2. Este guia — processo reutilizavel de auditoria, planejamento, secrets, integracoes e construcao.
3. O repositorio de implementacao e os repositorios de referencia pertinentes.
4. A pasta de imagens aprovadas, com orientacao explicita para ignorar `imagens/arquivadas/`.

Em futuros aplicativos, trocar a especificacao do CareerHub por uma especificacao propria, preencher o prompt mestre e conservar deste guia apenas as secoes de processo e integracoes que se aplicarem.
