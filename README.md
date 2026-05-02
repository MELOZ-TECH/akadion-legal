# Documentos Legais — Akadion

Esta pasta contém os documentos legais oficiais do app Akadion, que são exigidos pelas lojas (App Store + Play Console) e pela LGPD.

## Arquivos

- **`privacy.md`** — Política de Privacidade (fonte em Markdown, pode ser editada)
- **`terms.md`** — Termos de Uso (fonte em Markdown)
- **`index.html`** — Landing page que linka para os dois documentos
- **`privacy.html`** — Versão HTML da política (gerada a partir do .md)
- **`terms.html`** — Versão HTML dos termos (gerada a partir do .md)

## Como hospedar (GitHub Pages — gratuito)

### Opção 1: Mesmo repo do app (mais simples)

1. No GitHub: `Settings → Pages`
2. Source: **Deploy from a branch**
3. Branch: `main` (ou a branch de produção)
4. Folder: `/docs` (a pasta `legal/` ficará dentro)
5. Save

URLs resultantes:
- `https://meloz-tech.github.io/akadion-app/legal/`
- `https://meloz-tech.github.io/akadion-app/legal/privacy.html`
- `https://meloz-tech.github.io/akadion-app/legal/terms.html`

### Opção 2: Repo dedicado (mais limpo, recomendado)

1. Criar repo público novo: `MELOZ-TECH/akadion-legal`
2. Copiar os 3 HTML para a raiz
3. Settings → Pages → Source: `main` / root
4. URLs:
   - `https://meloz-tech.github.io/akadion-legal/`
   - `https://meloz-tech.github.io/akadion-legal/privacy.html`
   - `https://meloz-tech.github.io/akadion-legal/terms.html`

## Como gerar HTML a partir do Markdown

Os arquivos `.md` são a fonte de verdade. Quando atualizar, regerar HTML com:

```bash
# Usando pandoc (instalar com: apt install pandoc)
pandoc privacy.md -o privacy.html --standalone --css style.css --metadata title="Política de Privacidade — Akadion"
pandoc terms.md -o terms.html --standalone --css style.css --metadata title="Termos de Uso — Akadion"
```

Ou copia o `.md` em qualquer conversor online (markdown-to-html) e cola no `.html`.

## Quem revisa

1. **Conteúdo técnico** (o que coletamos, com quais terceiros) — Caique (dev)
2. **Decisões de negócio** (políticas de retenção, escopo) — Lucas (cliente)
3. **Revisão jurídica** — opcional, recomendado antes do lançamento público (não obrigatório para teste fechado)

## Atualizações

Sempre que mudar:
- Atualizar a data "Última atualização" no topo dos documentos
- Notificar usuários ativos via email/in-app se for mudança relevante (Art. 8º LGPD)
- Versionar via Git para histórico de auditoria
