# Estética Avançada Carina Santana — Landing Page

Landing page estática (HTML + CSS + JS puro), mobile-first, para a
Estética Avançada Carina Santana em Salvador - BA.

## Arquivos

```
/
├── index.html          → estrutura da página
├── style.css           → estilos (tokens de cor/tipografia no topo do arquivo)
├── script.js           → menu mobile, header sticky, links de WhatsApp, animações
├── vercel.json          → configuração para deploy na Vercel
└── assets/
    └── images/          → imagens (placeholders — ver abaixo)
```

## 📸 Imagens que precisam ser substituídas

Todas as imagens atuais são **placeholders elegantes gerados automaticamente**
(sem fotos de outras pessoas), para manter a identidade visual sem usar fotos
que não sejam da Carina. Substitua pelos arquivos reais mantendo os **mesmos
nomes de arquivo** (ou atualize o `src` no `index.html`):

- `assets/images/hero-carina.jpg` — foto de destaque da Carina (seção topo)
- `assets/images/sobre-carina.jpg` — foto da Carina (seção "Sobre")
- `assets/images/tratamento-*.jpg` (8 arquivos) — fotos dos procedimentos/ambiente
- `assets/images/instagram-1.jpg`, `2.jpg`, `3.jpg` — prints/fotos do Instagram
- `assets/images/og-cover.jpg` — imagem de compartilhamento (redes sociais)
- `assets/images/favicon.png` — ícone da aba do navegador

No próprio código HTML, os pontos que precisam de foto real estão marcados com:
```html
<!-- SUBSTITUIR PELA FOTO REAL DA CARINA -->
```

## ✏️ Onde alterar informações no futuro

| Informação | Onde alterar |
|---|---|
| Telefone / WhatsApp | `script.js` → constante `WHATSAPP_NUMBER` (linha ~6) |
| Mensagem automática do WhatsApp | `script.js` → constante `DEFAULT_MESSAGE` |
| Telefone exibido em texto | `index.html` → seção "Localização" (`(71) 98141-5404`) e `tel:` link |
| Instagram | `index.html` → todos os links `https://www.instagram.com/carinaaesteticista/` |
| Endereço / mapa | `index.html` → seção `#localizacao` (texto, link "Como chegar" e `iframe` do mapa) |
| Cores da marca | `style.css` → bloco `:root` no topo (variáveis `--bg`, `--brown`, `--rose`, etc.) |
| Textos dos tratamentos | `index.html` → seção `#tratamentos`, cada `<article class="tcard">` |
| Avaliações | `index.html` → seção `#avaliacoes` |

## ▶️ Como executar localmente

Não é necessário instalar nada. Duas opções:

**Opção 1 — abrir direto:**
Dê duplo clique em `index.html` (funciona, mas o mapa e algumas fontes
carregam melhor com um servidor local).

**Opção 2 — servidor local simples (recomendado):**
```bash
# Com Python instalado
cd caminho/para/o/projeto
python3 -m http.server 8080
```
Depois acesse `http://localhost:8080` no navegador.

## 🚀 Como publicar na Vercel

1. Crie uma conta gratuita em https://vercel.com
2. Instale a CLI (opcional): `npm i -g vercel`
3. Na pasta do projeto, rode:
   ```bash
   vercel
   ```
   Ou, mais simples: acesse o painel da Vercel → **Add New Project** →
   faça upload da pasta (ou conecte um repositório GitHub com estes arquivos)
   → **Deploy**. Como é um site estático, nenhuma configuração adicional é
   necessária além do `vercel.json` incluído.
4. Após o deploy, você pode conectar um domínio próprio nas configurações
   do projeto na Vercel.

O mesmo pacote de arquivos também funciona em qualquer hospedagem estática
(Hostinger, GitHub Pages, etc.) — basta enviar os arquivos para a raiz do
domínio.
