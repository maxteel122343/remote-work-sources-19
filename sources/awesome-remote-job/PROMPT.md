# RemoteHub Super App - Prompt Completo

Crie um super app moderno chamado **RemoteHub** — a plataforma definitiva para trabalho remoto, baseada na curadoria deste repositório (awesome-remote-job).

## Stack sugerida
- Next.js 15 + TypeScript + Tailwind CSS + Shadcn/UI
- Supabase (autenticação + banco de dados)
- Vercel para deploy
- Design **light mode** profissional, limpo, com fundo branco/cinza claro e acentos em azul/teal
- Mobile-first, mas com excelente versão web
- Interface minimalista, muito espaço em branco, tipografia perfeita, cards com sombras suaves

## Funcionalidades principais (todas devem estar implementadas)

### 1. Home / Dashboard
- Saudacao personalizada + barra de busca global
- Seção “Vagas do dia” com cards limpos (título, empresa, salário, badge remote)
- Empresas Remote DNA em destaque
- Atalhos rápidos para Recursos, Nômades e IA
- Bottom navigation: Home | Vagas | Empresas | Recursos | Perfil

### 2. Agregador de Vagas
- Busca avançada com filtros: remoto, tempo integral/parcial, faixa salarial, stack, senioridade
- Cards de vaga profissionais: logo da empresa, título, localização “Remote”, salário, tags de tecnologia, botões Salvar e Candidatar
- Integração com APIs/RSS de Remotive, RemoteOK, We Work Remotely, Himalayas etc.
- Possibilidade de salvar vaga e marcar como “candidatada”

### 3. Diretório de Empresas (Remote DNA)
- Lista limpa de empresas com remote DNA
- Filtros por tamanho, área, país
- Card: logo, nome, descrição curta, badge Remote-first, link para careers
- Página de detalhe da empresa

### 4. Diretório de Recursos
- Categorias: Job Boards, Ferramentas, Artigos & Posts, Podcasts, Livros, Housing, Comunidades
- Cards limpos com ícone, título, descrição curta e link externo
- Busca e favoritos

### 5. Recomendações com IA
- Usuário informa skills, experiência e preferências
- IA sugere vagas, empresas e recursos personalizados com explicação curta
- Atualização diária

### 6. Seção Nômades Digitais
- Mapa interativo com cidades ranqueadas
- Cards combinando housing + co-working + oportunidades de trabalho
- Filtros por orçamento e estilo de vida

### 7. Perfil e Dashboard do Usuário
- Foto, nome, skills em tags
- Estatísticas: vagas salvas, candidaturas, alertas ativos
- Abas: Favoritos, Candidaturas, Alertas, Configurações

### 8. Favoritos e Alertas
- Lista de vagas salvas com status
- Criação de alertas por palavra-chave, empresa ou job board
- Notificações

## Mockups de referência (light mode, profissional e limpo)
Os mockups visuais das telas principais foram gerados e devem ser seguidos de perto:
- Home / Dashboard: saudacao + busca + vagas do dia + empresas + bottom nav
- Agregador de Vagas: filtros + cards ricos com logo, salario, tags, salvar/candidatar
- Empresas Remote DNA: lista limpa com badges
- Diretório de Recursos: abas por categoria
- Recomendações com IA: skills + sugestoes personalizadas
- Nômades Digitais: mapa + cards de housing/work
- Perfil do Usuário: stats + abas
- Favoritos e Alertas: lista de salvos + criação de alertas

## Requisitos de qualidade
- Código limpo, tipado e componentizado
- Design profissional, limpo e claro (light mode) exatamente como os mockups
- Responsivo perfeito
- Performance alta
- Dados inicialmente populados a partir do parsing do README.md deste repositório

Entregue o app completo, bonito, limpo e funcional, pronto para deploy.
