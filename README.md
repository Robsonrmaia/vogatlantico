# VOG Atlântico · Plano de Gestão 2027–2028

Site de apresentação da **Chapa Trabalho e Transparência** — Silvio Marcos (síndico) e Indaiá Coutinho (subsíndica).

- 14/12/2026 — apresentação das propostas
- 15/12/2026 — eleição condominial

## Estrutura

```
index.html      página única (HTML + CSS + JS, sem build)
img/            fotos reais do condomínio
```

## Recursos

- Hero com foto da portaria em movimento lento e contagem regressiva para a eleição
- 8 propostas em cartões interativos (abrir/fechar, "Abrir todas")
- Faixa com efeito parallax na foto da piscina
- Galeria de fotos com arraste e setas
- Cronograma interativo (90 dias · 3–12 meses · 12–24 meses)
- Ciclo animado "Planejar · Executar · Acompanhar · Prestar contas"
- **Modo apresentação**: botão "Apresentar" → tela cheia; navegue com ↓/↑, espaço, PageDown/PageUp; Esc sai
- Responsivo (celular/WhatsApp) e respeita "reduzir movimento"

## Adicionar mais fotos

1. Coloque o arquivo em `img/` (JPG ~1600px de largura).
2. No `index.html`, procure `const FOTOS=[` e adicione uma linha:
   ```js
   ['img/salao.jpg','Salão de festas'],
   ```

## Publicar

- **GitHub Pages**: Settings → Pages → Branch `main` / root.
- **Vercel**: importar o repositório (projeto estático, sem configuração).
