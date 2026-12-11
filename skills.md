Atue como Senior UI/UX Designer e Engenheiro Front-end. Sua única tarefa é redesenhar esteticamente a seção **"Minhas Skills"** (e **"My Skills"** em `languages/english.html`) do meu portfólio (`juniorpinho.dev`), deixando-a elegante, equilibrada, moderna e visualmente agradável.

### Regra Absoluta de Escopo
- **NÃO altere nenhuma outra seção do site** (Navbar, Hero, Sobre Mim, Experiência, Projetos, Formação, Contato ou Footer devem permanecer 100% intactos).
- **NÃO modifique o fundo global da página**, fontes globais ou cores de outras seções.
- **Evite clichês visuais de sites gerados por IA** (sem neon exagerado, sem sombras pesadas coloridas, sem gradiente arco-íris e sem barras de porcentagem).
- Use **prefixo exclusivo** nas classes CSS novas (ex.: `.jp-skills-*`) para não gerar nenhum conflito com o restante do `css/style.css`.

---

### 1. Conceito Visual e Arquitetura de Layout (`.jp-skills-*`)

Crie um visual limpo, bem espaçado e com acabamento refinado sobre o fundo azul-marinho existente do site:

1. **Barra de Navegação por Abas (Tabs Segmentadas) no Topo:**
   - Centralize uma barra discreta com 5 abas clicáveis (`Todas`, `Desenvolvimento Web`, `Redes & Cloud`, `Segurança & Gestão`, `Suporte & Sistemas`) — e suas equivalentes em inglês (`All`, `Web Development`, `Networking & Cloud`, `Security & Management`, `Support & OS`).
   - Estilo *Segmented Control* elegante: container com borda sutil (`1px solid rgba(255, 255, 255, 0.12)`), fundo escuro translúcido (`rgba(10, 22, 40, 0.6)`), `border-radius: 10px`, `padding: 4px`.
   - A aba ativa ganha destaque sólido limpo em dourado (`#E5B822`) com texto escuro (`#0B192C`) em negrito e transição suave (`0.2s ease`).
   - Em telas mobile (`< 768px`), permita rolagem horizontal suave sem quebrar o layout (`overflow-x: auto`, `white-space: nowrap`, scrollbar oculta).

2. **Grid de Cards Equilibrado (2x2 no Desktop, 1 Coluna no Mobile):**
   - Quando a aba **Todas** estiver selecionada, exiba os **4 cards** em um grid simétrico de 2 colunas (`grid-template-columns: repeat(2, 1fr)`, `gap: 24px`, `align-items: stretch`).
   - Quando uma aba específica for clicada, exiba o card selecionado centralizado (`max-width: 820px; margin: 0 auto`) com animação sutil de fade-in (`opacity` + `translateY(6px)`).

3. **Design Interno de Cada Card (Acabamento Editorial & Hierarquia):**
   - **Superfície:** Fundo azul-marinho ligeiramente mais claro que o fundo da página (`#0F233C` ou `rgba(17, 38, 66, 0.75)`), borda fina refinada (`1px solid rgba(229, 184, 34, 0.25)`), `border-radius: 14px`, `padding: 28px`.
   - **Hover sutil:** Apenas realce da borda para `rgba(229, 184, 34, 0.65)` e leve elevação (`transform: translateY(-2px)`), mantendo sobriedade.
   - **Cabeçalho do Card:**
     - À esquerda: Ícone vetorial minimalista (SVG inline `22px`, traço fino `1.75px` em dourado `#E5B822`) representando a área + Título da categoria bem alinhado (`font-size: 1.2rem`, `font-weight: 700`).
     - À direita: Subtítulo curto/tag discreta resumindo o domínio (ex.: `Full Stack & APIs`, `Infra & Deploy`, `AppSec, LGPD & Ágil`, `Sistemas & Help Desk`).
     - Linha divisória fina (`1px solid rgba(255, 255, 255, 0.08)`) separando o cabeçalho do conteúdo.
   - **Organização Interna em 2 Blocos Claros (sem barras de porcentagem):**
     - **Subgrupo 1 — `Stack Principal / Produção`:** Rótulo pequeno em caixa alta (`font-size: 0.72rem`, `letter-spacing: 0.08em`, cor dourada suave) seguido pelas pílulas principais.
     - **Subgrupo 2 — `Projetos & Estudo Avançado`:** Rótulo pequeno em caixa alta (`font-size: 0.72rem`, `letter-spacing: 0.08em`, cor cinza-azulado `#94A3B8`) seguido pelas pílulas complementares.
   - **Estilo das Pílulas (Skill Chips):**
     - Pílulas de **Produção**: Fundo `rgba(229, 184, 34, 0.10)`, borda `1px solid rgba(229, 184, 34, 0.35)`, texto `#F8FAFC` (`font-weight: 500`), `padding: 6px 13px`, `border-radius: 8px`, `font-size: 0.875rem`.
     - Pílulas de **Projetos & Estudo**: Fundo `rgba(255, 255, 255, 0.04)`, borda `1px solid rgba(255, 255, 255, 0.12)`, texto `#CBD5E1`, `padding: 6px 13px`, `border-radius: 8px`, `font-size: 0.875rem`.
     - Micro-interação no hover da pílula: leve destaque na borda e no texto, sem deslocar os itens vizinhos.

---

### 2. Conteúdo Exato dos 4 Cards (Alinhado ao Currículo)

1. **Desenvolvimento Web** (`Full Stack & APIs`)
   - **Produção / Uso Diário:** `JavaScript`, `TypeScript`, `React`, `Next.js`, `Node.js`, `Express.js`, `HTML5 & CSS3`, `Tailwind CSS`, `APIs REST`, `SQL & PostgreSQL`, `Prisma ORM`, `Supabase`, `Autenticação JWT`, `Integração com APIs de IA`
   - **Projetos & Estudo Avançado:** `Java`, `Spring Boot`, `React Native`, `Redux`, `Sequelize`

2. **Redes e Cloud** (`Infraestrutura & Deploy`)
   - **Produção / Uso Diário:** `DNS & Cloudflare`, `SSL/TLS`, `TCP/IP & DHCP`, `Troubleshooting de Redes`, `Vercel`, `CI/CD`
   - **Projetos & Estudo Avançado:** `NAT, Firewall & VPN`, `AWS (EC2, S3, Lambda)`, `Docker`

3. **Segurança da Informação e Gestão** (`AppSec, LGPD & Ágil`)
   - **Produção / Uso Diário:** `Secure Coding`, `LGPD`, `Controle de Acesso (IAM)`, `Git & GitHub`, `GitFlow`, `Scrum & Kanban`, `Jira & Trello`
   - **Projetos & Estudo Avançado:** `Zero Trust`, `Bitbucket`, `Product Owner (Modelo Squad)`

4. **Suporte Técnico e Sistemas Operacionais** (`Windows, Linux & Operação`)
   - **Produção / Uso Diário:** `Windows (Diagnóstico & Otimização)`, `Gerenciamento de Processos`, `Help Desk / Service Desk`, `Documentação Técnica`, `Diagnóstico de Hardware`
   - **Projetos & Estudo Avançado:** `Linux & Kali Linux (CLI / Bash)`

---

### 3. Validação Final
1. Atualize tanto o `index.html` (PT) quanto o `languages/english.html` (EN) mantendo a paridade visual e funcional das abas.
2. Remova apenas as regras CSS antigas exclusivas das barras de porcentagem de skills que não são mais usadas, mantendo todo o restante do `css/style.css` intocado.
3. Rode `git diff --stat` ao final para comprovar que a alteração ficou restrita à seção de Skills.