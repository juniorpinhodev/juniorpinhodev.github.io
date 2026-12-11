Atue como Engenheiro de Software Sênior. Investigue e corrija o botão de download do currículo do meu portfólio (`juniorpinho.dev`) para que ele aponte e baixe corretamente o arquivo `PDF/CV Desenvolvedor - JEDIR DE OLIVEIRA PINHO JUNIOR.pdf`.

### Regra de Escopo
- **NÃO altere o design visual, CSS ou estrutura estética** do site. Atue exclusivamente nos arquivos da pasta `PDF/`, nos caminhos de download (`href` / `download` / JS) e no rastreamento do Git.

---

### Passo 1: Diagnóstico Completo
1. Liste todos os arquivos dentro da pasta `PDF/` (e qualquer `.pdf` no repositório) para inspecionar os nomes exatos e identificar se há extensão duplicada (como `CV Desenvolvedor - JEDIR DE OLIVEIRA PINHO JUNIOR.pdf.pdf`) ou diferenças de caixa/espaços.
2. Busque em todos os arquivos `.html`, `.js` e `.xml` do projeto por referências a `.pdf`, `CV`, `curriculo` ou `download` (incluindo `index.html`, `languages/english.html`, `js/script.js` e `sitemap.xml`).
3. Verifique o `git status` e a branch atual para confirmar se o PDF está rastreado e atualizado no Git.

---

### Passo 2: Padronização e Correção
1. **Garanta o nome exato do arquivo na pasta `PDF/`:**
   - Certifique-se de que o arquivo atualizado esteja salvo exatamente como:
     `PDF/CV Desenvolvedor - JEDIR DE OLIVEIRA PINHO JUNIOR.pdf`
   - Caso exista um arquivo com extensão duplicada (`.pdf.pdf`), renomeie-o para remover o `.pdf` extra mantendo o conteúdo mais recente.
2. **Corrija os links de download no código (tratando espaços na URL):**
   - No `index.html`: aponte o link de download para `./PDF/CV%20Desenvolvedor%20-%20JEDIR%20DE%20OLIVEIRA%20PINHO%20JUNIOR.pdf` (ou `./PDF/CV Desenvolvedor - JEDIR DE OLIVEIRA PINHO JUNIOR.pdf`) com o atributo `download="CV Desenvolvedor - JEDIR DE OLIVEIRA PINHO JUNIOR.pdf"`.
   - No `languages/english.html` (e quaisquer outras subpáginas): aponte o caminho relativo corretamente para `../PDF/CV%20Desenvolvedor%20-%20JEDIR%20DE%20OLIVEIRA%20PINHO%20JUNIOR.pdf` com `download="CV Desenvolvedor - JEDIR DE OLIVEIRA PINHO JUNIOR.pdf"`.
   - Caso haja algum script em `js/script.js` disparando ou alterando o download dinamicamente, atualize o caminho lá também.
3. **Atualize o `sitemap.xml` (se houver referência ao PDF):** Garanta que a URL codificada (`https://juniorpinho.dev/PDF/CV%20Desenvolvedor%20-%20JEDIR%20DE%20OLIVEIRA%20PINHO%20JUNIOR.pdf`) corresponda ao arquivo real.

---

### Passo 3: Validação e Entrega
1. Valide via script/terminal que o arquivo `PDF/CV Desenvolvedor - JEDIR DE OLIVEIRA PINHO JUNIOR.pdf` existe, tem tamanho válido (`> 0 bytes`) e que os links nos arquivos HTML apontam exatamente para ele sem erro 404.
2. Apresente o diagnóstico do que causou o erro e exiba o `git status` final pronto para `git add`, `commit` e `push`.